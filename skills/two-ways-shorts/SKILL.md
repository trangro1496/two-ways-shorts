---
name: two-ways-shorts
description: Plan, script, gate and render faceless "two ways, one object" YouTube Shorts / Reels / TikToks: a split screen, the same stick figure starting from the same spot, one big central object (battery, rock, jar, clock) changing state, and the result shown on the body (slump vs Y-pose with a red star). Includes topic rules, hook wording rules, a five-question gate before rendering, the Remotion template workflow, and how to read retention. Use when the user wants Shorts ideas, a faceless Shorts format, a stick-figure split-screen video, to review a Shorts script, to render with the Two Ways template, or asks why a Short got low views.
---

# Two Ways Shorts

The question: **will viewers stay (viewed vs swiped away) at 60% or more?** On the channel this format came from, that number alone separated Shorts stuck at ~1K views from the ones YouTube pushed further.

## Where the rules come from
A faceless self-improvement Shorts channel, 282 public Shorts, YouTube Studio data read in December 2026:

| Stayed to watch (viewed vs swiped) | Videos | Median views | Videos ≥ 1.5K |
|---|---|---|---|
| < 40% | 144 | 869 | 1 |
| 40–50% | 74 | 1,026 | 5 |
| 50–60% | 43 | 1,025 | 10 |
| ≥ 60% | 21 | 1,525 | 11 |

The three biggest videos (26K, 14K, 10K views; 68–76% stayed) all used the format below. Trending music, posting volume and broad topic did NOT separate winners from losers; the storytelling did. One channel, one niche: treat these as strong starting rules, then measure your own.

## The format
**Topic:** something the viewer does TODAY, tied to a time, the body or a real object: showering, the hard task in the morning, small chores filling the day, payday, a run.
- **Hook = the viewer's own excuse or question**, in everyday words: "Hard task later, easy stuff first?", "Showered but still sleepy?", "Busy all day but the big task waits?"
- Best wording: the paradox "… but still …?" Second best: the excuse ending in "first?" / "right?". 7–9 words, with a question mark. Adding "you" or a number did not help. Avoid quotes.
- Avoid (bottom of the channel, 12–35% stayed): tax and policy, animal fables, slogans ("failure is…"), holidays, abstract money questions.

**Picture:** top and bottom halves, the same stick figure, the same starting point.
1. ONE big central object that visibly changes state within 12 s: a rock pushed up a slope, a battery filling or draining, a jar of big stones vs pebbles, a progress clock. The object tells the story, not the text.
2. The result shows on the BODY: one side slumps, the other raises arms in a Y with a glowing red star.
3. Something moves every ~1.5 s; no frame still for more than 2 s; the end leads back to the start (loop).
4. **Mute-the-text test:** cover all text in a frame grid. Can you still tell who wins and why?
- Failures seen: a figure sitting still at a desk with the idea living in labels ("WAITING FOR MOOD", "BLANK PAGE"): 12–18% stayed.

**Visual hook, 0–2 s** (top 5 vs bottom 5 videos, frames at 0 / 0.5 / 1 / 2 s):
- Frame 0 already shows the big object, about a quarter of the width.
- Motion within the first 0.5 s (a step, water, a stone dropping).
- Figures stand or walk, never sit at a desk. At most three objects per half. No label needed to understand the first 2 s.

**Sound:** sound effects plus warm, uplifting music or piano tested best (67% and 60% stayed in a 6-version test of 4 videos each, a trend, not a law); SFX only 44%, mysterious music 42–45%. Use music you have the rights to (YouTube Audio Library is free). Loudness about −14 LUFS.

**Text:** hook 2 lines ≤ 19 characters per line, only 0–2 s. Closing line 2 lines ≤ 25 characters per line, one complete sentence. Object tag 1–2 words. No call to action on screen (put it in the description). No fragments, jargon or trailing "…".

**Length:** 12–13 s.

## Workflow for a batch of 8
1. **Pick 8 everyday topics**, each with one object that can change state. Re-angle your own top topics first.
2. **Gate each script** (fail one question → rewrite, do not render):
   - a. Does the viewer do this today or this week?
   - b. What is the object, and from which state to which state?
   - c. With the text covered, does the frame grid show who wins?
   - d. Is the hook something the viewer says to themselves?
   - e. Is the object big in frame 0, and does something move before 0.5 s?
3. **Render** with the Remotion template (`template/`): add the script to `scripts.json`, then `npm run render -- <id>`. Field rules are in `template/src/types.ts`. Check a frame grid: `ffmpeg -i out/<id>.mp4 -vf "select='not(mod(n\,45))',scale=270:480,tile=9x1" -frames:v 1 grid.png`.
4. **Music:** add in your editor or `ffmpeg -i out/<id>.mp4 -i music.mp3 -shortest -c:v copy -c:a aac final.mp4`.
5. **Post** 3–4 a day at regular times.
6. **Read after 4 days** in YouTube Studio → Content → Shorts → "Viewed vs swiped away": ≥ 60% = works, 50–60% = close, < 40% = format broken. For each miss, name the gate question it failed.

## Report format
Per batch: `Video | Hook | Object | Stayed % | Views (Studio, date) | Gate failed`, plus at least three data doubts (videos younger than 4 days, posting time differences, duplicate titles).
