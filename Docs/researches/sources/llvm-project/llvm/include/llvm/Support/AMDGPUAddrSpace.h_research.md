# Research: sources/llvm-project/llvm/include/llvm/Support/AMDGPUAddrSpace.h

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/AMDGPUAddrSpace.h`
Purpose: AMDGPU address-space definitions and helper utilities for LLVM, DWARF mapping, and null pointer semantics.

Important symbols/configuration: `AMDGPUAS` enumerates GPU address spaces, including flat/global/local/private/constant/buffer/resource and constant buffer slots; helpers classify flat/global/constant spaces; `DWARFAS` defines DWARF encodings; `mapToDWARFAddrSpace` is constexpr table-driven; `getNullPointerValue` returns `-1` for private/local/region and `0` otherwise.

Dependencies: only `<cstdint>`.

Integration role: shared backend/tooling constants for codegen, debug info, and IR lowering decisions around address spaces.

Risks: comments note some internal spaces can be renumbered, while others must not be reordered. Several aliases intentionally overlap numerically (`PARAM_D_ADDRESS = 6`, `CONSTANT_ADDRESS_32BIT = 6`; `PARAM_I_ADDRESS = 7`, `BUFFER_FAT_POINTER = 7`), so semantic interpretation is context-dependent.

Study notes: distinguish architectural address spaces from DWARF encodings; the null-pointer convention is target-specific and not uniformly zero.
