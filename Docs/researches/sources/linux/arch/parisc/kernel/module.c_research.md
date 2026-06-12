# Research: sources/linux/arch/parisc/kernel/module.c

## Purpose
`module.c` implements PA-RISC-specific kernel module loading details: section sizing for relocation support data, relocation application for both 32-bit and 64-bit ELF modules, creation of GOT/function-descriptor/stub entries, unwind-table registration, alternative patching, and final module symbol-table cleanup.

## Important APIs/data structures
- Small relocation encoders/helpers:
  - `reassemble_14()`, `reassemble_16a()`, `reassemble_17()`, `reassemble_21()`, `reassemble_22()`
  - `lsel/rsel/lrsel/rrsel`, `RELOC_REACHABLE`, `CHECK_RELOC`
- PA-RISC module support tables:
  - `struct got_entry`
  - `struct stub_entry`
  - per-section bookkeeping in `me->arch.section[]`
- Sizing/count helpers:
  - `count_gots()`
  - `count_fdescs()`
  - `count_stubs()`
  - `arch_mod_section_prepend()`
  - `module_frob_arch_sections()`
- Allocation/lookup helpers:
  - `get_got()`
  - `get_fdesc()`
  - `get_stub()`
- Core relocation entry point:
  - `apply_relocate_add()` with separate 32-bit and 64-bit implementations
- Finalization/cleanup:
  - `module_finalize()`
  - `module_arch_cleanup()`
  - `module_arch_freeing_init()`
  - `dereference_module_function_descriptor()` (64-bit)

## Control flow
- Before memory layout is fixed, `module_frob_arch_sections()` scans relocation sections:
  - counts needed GOT entries, function descriptors, and branch stubs
  - records per-target-section stub counts
  - expands `MOD_TEXT` to reserve GOT and fdesc areas
- `arch_mod_section_prepend()` requests extra bytes in front of each code section for that section’s relocation stubs.
- During relocation:
  - the 32-bit path handles direct, DP-relative, section/segment-relative, and PC-relative relocations, creating direct branch stubs when the branch target is out of range
  - the 64-bit path additionally handles GOT-relative loads, function descriptors (`R_PARISC_FPTR64`), and distinct stub types for GOT, millicode, and direct intra-module branches
- `get_stub()` lazily carves stub space from the reserved per-section prefix and emits architecture-specific instruction sequences.
- `module_finalize()`:
  - registers the unwind table
  - enforces `MAX_GOTS`
  - frees temporary section bookkeeping
  - compacts the symbol table by dropping `.L*` locals
  - applies `.altinstructions`
  - on dynamic ftrace builds, relocates the ftrace callsite section
- `module_arch_cleanup()` removes the unwind table on unload.

## Dependencies
- Generic module loader ELF interfaces and memory layout.
- PA-RISC unwind support, live alternatives patching, and optional dynamic ftrace relocation.
- 64-bit ABI function descriptors and `within_module()` checks.

## Integration points
- This file is on the critical path for every PA-RISC loadable kernel module.
- Ftrace, unwind, and alternatives each hook into `module_finalize()`.
- Branch stub and GOT/fdesc generation encode PA-RISC calling conventions that external module toolchains must match.

## Risks
- Relocation correctness is highly architecture-specific; a wrong bitfield encoding or range check will produce silently broken code.
- Stub reservation depends on accurate pre-counting in `module_frob_arch_sections()`; undercounting causes `BUG_ON()` or memory corruption.
- The file explicitly documents non-ABI-compliant `SEGREL32` handling as a deliberate unwind-table hack.
- 64-bit modules are constrained by `MAX_GOTS`; overflow aborts finalization.

## Test/build signals
- Strong config split between 32-bit and 64-bit implementations; both need separate coverage.
- Useful runtime signals include successful loading of large modules that need stubs/GOT entries, correct unwinding, and working ftrace in modules.
- Debug logging (`pr_debug`) exists around relocation, GOT/fdesc creation, and finalize-time behavior for targeted diagnosis.
