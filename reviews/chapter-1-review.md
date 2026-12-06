# Chapter 1 mathematical review

Scope: lectures 1.1–1.8, reviewed against repository sync commit ee8d511.
Status: source corrections complete; full compiled-PDF review pending.

## Significant corrections

| Lecture | Corrections |
|---|---|
| 1.1 | Fixed the sign of the integration constant in Example 3 (+2 ln 2); stated t>0. Replaced claims that other equations are impossible and that every first-order DE has a complete one-constant solution family. Clarified continuity for the FTC, elementary versus integral-form antiderivatives, and the falling-rock model's time range. Fixed the theorem title argument. |
| 1.2 | Corrected plotted exponential coefficients and IC positions to match their labels. Qualified nonintersection by uniqueness. Distinguished continuous decay rates from discrete percentage losses; retained the bouncing-ball example as a sequence with the correct exponential interpolation. Replaced the unsupported snowball growth example. Corrected claims that unbounded slopes imply vertical tangents/asymptotes and explicitly solved the slope-analysis IVP. |
| 1.3 | Fixed 6A=3 to 3A=6 in partial fractions. Tracked the positive/nonzero range when renaming exponentiated constants and included lost zero solutions. Corrected the definition of a rational function and stated the singular time restriction in Example 2. |
| 1.4 | Fixed the misplaced x in the integrating-factor multiplication. Matched coefficients rather than dividing by an unknown x. Specified a nonzero integrating-factor multiplier and the positive-time interval used in Example 2. |
| 1.5 | Corrected the Fahrenheit freezing time to 33.6 minutes. Distinguished cooling rate from a physical heat-transfer coefficient, corrected the instantaneous-transfer assumption, completed the heating/cooling caption, and clarified asymptotic approach to ambient temperature. Corrected count/rate and mass/volume-flow units. |
| 1.6 | Stated regularity/uniqueness assumptions and restricted invariance to the time interval of existence. Clarified stable versus attracting and the three-way phase-line classification. Fixed two unbalanced parentheses in TikZ plot expressions. |
| 1.7 | Corrected tripling per minute to B'=(ln 3)B. Distinguished continuous rates from finite-month percentage changes. Corrected 500-0.15B to 50-0.15B. Excluded the zero-population case from claims of convergence to carrying capacity and stated that constant harvesting stops at extinction. |
| 1.8 | Distinguished failure of theorem hypotheses from proof of nonuniqueness; supplied two actual solutions. Corrected the exponential and square-root-example plots to satisfy the displayed equations and match their coordinates. Clarified differentiability, smoothness, one-sided boundary solutions, and the interval guaranteed by the linear theorem. Renamed an awkward TikZ macro. |

## Verification

- Read the active content of all eight source files and checked examples, sign analyses, classifications, and figure code.
- Inspected both external direction-field graphics used in 1.2.
- Independently verified 13 solution formulas by symbolic differentiation/substitution and six associated initial conditions.
- Recomputed the bank doubling time (13.8629 years), cooling time (11.9439 minutes), and mixing time (6.67657 minutes).
- Checked LaTeX environment nesting and `git diff --check`.
- LuaLaTeX compilation was attempted but could not start: the available installation lacks `lualatex.fmt`. Metadata and the stylesheet were preserved.

## Before website upload

Compile all eight files with the current LuaLaTeX setup used for this repository. Check pagination, figure placement, and remaining compiler warnings. No updated PDFs were generated or published in this review. PDF accessibility certification is not part of this mathematical source audit. Chapters 2–5 and extra lectures have not yet been reviewed in this pass.
