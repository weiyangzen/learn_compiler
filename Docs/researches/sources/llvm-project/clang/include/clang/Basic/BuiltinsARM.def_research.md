# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsARM.def

Source group: `group-004783-7fe2fd2152de`
Grouped report: `Docs/researches/groups/group-004783-7fe2fd2152de_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsARM.def`
- Purpose: legacy macro-driven builtin database for ARM, matching the format of `Builtins.def` rather than TableGen. It enumerates ARM/ACLE/MSVC-facing builtins with encoded type strings, attribute strings, optional feature gates, and header/language routing.
- Important symbols/configuration: compatibility macros map `LANGBUILTIN`, `TARGET_BUILTIN`, and `TARGET_HEADER_BUILTIN` back to `BUILTIN` if the includer did not define them. Feature-gated entries include CRC32 (`"crc"`). Header-routed entries expose ACLE and MSVC intrinsics through `ARM_ACLE_H` or `INTRIN_H`.
- Visible builtin families: arithmetic/DSP ops (`smul*`, `qadd*`, `smlad*`), bit ops (`rbit`, `clz`, `cls`), exclusives/atomics (`ldrex*`, `strex*`, `_Interlocked*`), VFP/FPSCR, coprocessor access, CMSE security probes, barriers/prefetch/system register access, HINT instructions, and MSVC aliases.
- Dependencies: depends on external macro definitions from the includer and on Clang’s builtin type/attribute encoding conventions (`"iii"`, `"nc"`, etc.). Header/language constants such as `ARM_ACLE_H`, `ALL_MS_LANGUAGES`, and `INTRIN_H` must come from surrounding infrastructure, not this file.
- Integration role: this file feeds multiple target-specific builtin tables through repeated inclusion with different macro definitions. It bridges builtin recognition, ACLE header exposure, and MSVC compatibility intrinsics in one source.
- Risks: string encodings are terse and error-prone; a one-character mistake changes ABI or attributes silently. Because the file is macro-based, correctness also depends on includer context, and it lacks the stronger structure/documentation hooks present in `.td` files.
- Study notes: treat this as data, not executable logic. To understand a line, decode four things in order: builtin kind macro, prototype encoding, attribute string, and optional feature/header/language gate.
