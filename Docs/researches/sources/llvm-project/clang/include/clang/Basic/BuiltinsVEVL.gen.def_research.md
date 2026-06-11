# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsVEVL.gen.def

Source group: `group-004786-f84bad7c458e`
Grouped report: `Docs/researches/groups/group-004786-f84bad7c458e_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsVEVL.gen.def`
- Purpose: massive VE vector-length builtin table expressed as repeated `BUILTIN(name, type, attrs)` entries.
- Important symbols/configuration:
  - Every row defines a builtin identifier, encoded prototype string, and attribute string; almost all use `"n"` attributes here.
  - Naming patterns encode operation family and operand form, e.g. load/store (`vld*`, `vst*`), arithmetic (`vadd*`, `vsub*`, `vmul*`, `vdiv*`), comparisons, shifts, floating-point ops, mask creation/manipulation, gather/scatter, reductions, and fences/control ops.
  - Suffix patterns matter: forms like `vvvl`, `vsvl`, `vvmvl`, `vvvMvl`, etc. distinguish scalar/vector inputs, mask width (`V256b` vs `V512b`), merge operands, and explicit vector-length arguments (`Ui` is ubiquitous at the end).
- Dependencies: consumed via `BuiltinsVE.def`; its type strings depend on Clang’s builtin encoding scheme and VE-specific vector/mask types such as `V256d`, `V256b`, and `V512b`.
- Integration role: this is the bulk declaration surface for VE intrinsics. Frontend builtin recognition, overload shape, and later instruction selection all depend on these rows matching the backend’s expectations.
- Risks:
  - The file is extremely repetitive, so copy/paste drift is a real maintenance hazard.
  - Encoded signatures are hard to audit manually; a single misplaced width or suffix changes semantics.
  - Closely related masked/unmasked or packed/unpacked variants are easy to confuse.
- Study notes:
  - Do not read linearly. Study by opcode family and decode suffix conventions first.
  - Compare neighboring rows to infer the operand-shape grammar from the data already present.
  - The recurring final `Ui` suggests vector-length is a first-class part of most builtin call signatures.
