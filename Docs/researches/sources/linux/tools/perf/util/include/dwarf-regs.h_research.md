# Research: sources/linux/tools/perf/util/include/dwarf-regs.h

## Purpose
`dwarf-regs.h` declares perf helpers that translate between architecture register names, perf register numbers, and DWARF register numbers. It also defines host ELF machine identifiers used for architecture-specific register handling.

## Important APIs/Data Structures
The header backfills ELF constants for AArch64, C-SKY, C-SKY ABI flags, and LoongArch if the system `<elf.h>` lacks them. It derives `EM_HOST` and `EF_HOST` from compiler architecture macros. It defines sentinel pseudo-registers `DWARF_REG_PC` and `DWARF_REG_FB`.

When `HAVE_LIBDW_SUPPORT` is enabled, it declares `get_dwarf_regstr()`, `get_dwarf_regnum()`, `get_dwarf_regnum_for_perf_regnum()`, architecture-specific conversion helpers, C-SKY helpers, and `get_powerpc_regs()`. Without libdw support, inline stubs return `-1` or no-op.

## Control Flow
Compile-time architecture detection selects host ELF IDs. Compile-time libdw detection selects either the real declarations or stub inline behavior. Runtime control flow is implemented in corresponding source files outside this work item.

## Dependencies
The header includes `annotate.h` for `struct annotated_op_loc` and `<elf.h>` for ELF machine constants. It uses kernel/compiler-style types and annotations such as `u32`, `bool`, and `__maybe_unused` expected from the perf build environment.

## Integration Points
The file connects annotation, disassembly, ftrace register formatting, libdw unwinding support, and perf register sampling. Architecture-specific register conversion implementations plug into the generic prototypes declared here.

## Risks
Host architecture detection can fall back to `EM_NONE`, disabling precise mappings. ABI flags matter for C-SKY, so incorrect `EF_HOST` selection can map registers incorrectly. Non-libdw builds silently return failure for name-to-DWARF lookups, so callers must handle `-1`.

## Test/Build Signals
Builds should cover both `HAVE_LIBDW_SUPPORT` and no-libdw configurations. Functional tests should verify register mapping for host and cross-architecture cases, especially x86, arm/arm64, C-SKY ABI variants, LoongArch, PowerPC, RISC-V, s390, and MIPS.
