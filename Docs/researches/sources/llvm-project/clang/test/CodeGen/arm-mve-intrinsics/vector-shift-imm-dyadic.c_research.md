# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vector-shift-imm-dyadic.c

Source group: `group-005743-c34cc355f7ea`
Grouped report: `Docs/researches/groups/group-005743-c34cc355f7ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vector-shift-imm-dyadic.c`
Purpose: very large matrix for dyadic vector shift/insert/narrow intrinsics with immediate shifts: narrowing shifts (`vshrnbq`, `vshrntq` and rounded/saturating/unsigned combinations), and insert shifts (`vsliq`, `vsriq`), including predicated `_m` variants and overloaded `POLYMORPHIC` forms.

Important symbols/configuration: `+mve.fp` test mode, though visible ops are integer. The core lowering target is `@llvm.arm.mve.vshrn.*` / `.predicated.*` for all narrowing families, with multiple control immediates encoding saturation, rounding, signedness, unsigned-result, and bottom/top-half destination selection. `vsliq*` and `vsriq*` lower to dedicated `@llvm.arm.mve.vsli.*` / `vsri.*` intrinsics and predicated variants. Shift counts are compile-time constants chosen to hit different legal ranges.

Dependencies: `arm_mve.h`; MVE narrowing/insert intrinsics; predicate conversion helpers.

Integration role: validates Clang’s immediate encoding for a dense family of closely related MVE instructions where the public intrinsic names differ only by small semantic flags, and ensures overloaded wrappers preserve those flags.

Risks: highest copy-paste risk in the set. The ABI is compacted into several boolean/immediate fields inside `vshrn`, so a single wrong flag can still look superficially plausible. Since all tests are O0 IR checks, they mainly guard front-end lowering, not later instruction selection.

Study notes: this file is the clearest visible example of MVE intrinsic family compression in LLVM IR: many C intrinsic names map onto one backend intrinsic plus flag bits. When studying, group by semantic axes: bottom/top half, signed/unsigned source, saturating, rounding, signed-to-unsigned narrowing.
