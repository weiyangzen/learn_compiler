# Research: sources/llvm-project/clang/utils/convert_arm_neon.py

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/convert_arm_neon.py`
One-off conversion script that rewrites old ARM NEON TableGen protocol modifiers into the newer orthogonal modifier syntax. Core logic lives in `MOD_MAP`, `typespec_elt_size`, `get_resize`, `remap_protocol`, and the `INST` regex substitution; it integrates as migration tooling for `.td` intrinsics definitions. Risks are regex-limited input matching, heuristic width handling, explicit exceptions on unknown modifiers, and the script’s own comment that it was meant to be temporary.
