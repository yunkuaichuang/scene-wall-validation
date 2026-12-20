---
name: scene-wall-validation
description: Validate AI-video scenes with real finished samples before claiming, listing, or demoing them. Use when building a scene/template gallery, demo reel, capability matrix, or launch checklist for a video-generation product.
---

# Scene Wall Validation

A "scene wall" is the public gallery of scenarios a video tool claims to support. This skill keeps that wall honest: a scene earns its place only with a presentable, real-run finished piece — never with a mockup, a cherry-picked frame, or a plan.

## Core rule

Claim only what you have actually run end to end. If a scene has no finished sample that a stranger could watch and judge, it is not on the wall yet — it is on the roadmap.

## Workflow

1. **List candidate scenes by user scenario, not by model feature.** Name each scene after the job the user hires it for (e.g. "product-in-hand pitch", "knowledge explainer with inset presenter"), not after the underlying technique.
2. **Define the pass bar before running.** For each scene write down, in advance: duration, aspect ratio, what must be readable/visible (faces, product packaging, on-screen text), audio requirements (voiceover intelligibility, lip visibility if speaking), and the defects that disqualify a sample outright.
3. **Run real jobs, keep the evidence.** Generate with the same inputs a real user would supply. Save the finished file, the inputs, the run date, and the settings version together as an evidence pack. A screenshot of a good frame is not evidence; the watchable file is.
4. **Score against the pre-written bar, scene by scene.** Use separate standards per scene type — a dance clip and a talking-head explainer fail in different ways. Record pass / borderline / fail with the specific defect, not just a number.
5. **Wall only the passes.** Borderline scenes get optimisation runs first, then re-judging. Never pad the wall to a round number; a wall of five proven scenes beats twelve claimed ones. Wrong-scene use by misled users produces refunds and churn, not growth.
6. **Demo reels use only passed scenes, full length.** Show each passed scene for its real duration from the latest real run. Do not reuse old frames after the pipeline changes, and do not include scenes that have not passed.
7. **Re-validate after pipeline changes.** A model, prompt, or post-processing change invalidates old samples. Re-run the wall scenes and replace samples; a scene that regresses comes off the wall until it passes again.

## Evidence pack checklist (per scene)

- [ ] Finished video file, watchable start to finish
- [ ] Inputs used (material, script/copy, persona) and their rights status
- [ ] Run date and pipeline/settings version
- [ ] Pre-written pass bar and the judgement against it
- [ ] Known defects, even in passing samples
- [ ] Cost and wall-clock time of the run (for honest pricing/limits)

## Anti-patterns

- Listing a scene because a foundation model "should" be able to do it.
- Judging by a contact sheet or thumbnail instead of watching the full clip with sound.
- Quietly lowering the bar to fill the wall before a launch or demo.
- Keeping a scene on the wall after a pipeline change without a fresh run.
- Showing a sample produced with inputs no real user could supply.

## Output

A scene register: one row per scene with status (on wall / optimising / roadmap), evidence-pack link, last validated date, and the defect log for non-passing scenes.
