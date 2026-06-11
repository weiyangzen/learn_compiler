# Research: sources/llvm-project/llvm/lib/Object/MachOUniversalWriter.cpp

Source group: `group-006368-358036b78c57`
Grouped report: `Docs/researches/groups/group-006368-358036b78c57_research.md`

## `sources/llvm-project/llvm/lib/Object/MachOUniversalWriter.cpp`

Purpose: writer for Mach-O universal binaries plus `Slice` abstraction for describing per-architecture payloads.

Important symbols/configuration:
- Alignment policy:
  - `calculateFileAlignment` emulates `cctools lipo`: for non-object Mach-O, uses segment `vmaddr` trailing-zero count; for `MH_OBJECT`, uses max section alignment per segment and then minimum across segments.
  - `calculateAlignment` overrides with platform defaults for x86/PPC (`2^12`) and Darwin ARM (`2^14`), otherwise falls back to file-derived alignment.
- `Slice` wraps a `Binary` plus CPU metadata, arch string, and power-of-two alignment. Constructors support `Archive`, `MachOObjectFile`, and `IRObjectFile`.
- `Slice::create(const Archive&)` enforces that all archive members are either Mach-O or IR with identical CPU type/subtype, and rejects nested fat files or foreign member kinds.
- `getMachoCPUFromTriple` maps LLVM triples to Mach-O CPU metadata for IR inputs.
- `buildFatArchList` computes aligned offsets and emits either `fat_arch` or `fat_arch_64`, failing if offsets exceed field width.
- `writeUniversalArchsToStream` writes big-endian fat header/table and then each slice payload with zero-padding.
- `writeUniversalBinary` writes atomically through `sys::fs::TempFile`, preserving execute bits if any input slice is executable.

Dependencies/integration:
- Consumes `MachOObjectFile`, `Archive`, `IRObjectFile`, `Triple`, and Mach-O CPU mapping helpers.
- Pairs with `MachOUniversal.cpp`: this file serializes the format that the reader validates.
- Likely used by lipo-style tooling or LLVM utilities composing universal outputs from existing binaries.

Risks:
- Output ordering is exactly input `Slices` order; no canonical arch sorting is applied here.
- Archive slice architecture is inferred from members; empty archives without explicit architecture are rejected.
- Alignment heuristics intentionally follow cctools compatibility, so they are format-convention-driven rather than purely structural.

Study notes:
- The two most important pieces are CPU derivation for IR/archive inputs and offset/alignment computation.
- The template split between `fat_arch` and `fat_arch_64` is minimal and mostly about offset field width and serialization.
