# Research: sources/linux/arch/powerpc/mm/ptdump/Makefile

## Purpose
- Declares which ptdump components are built for each PowerPC MMU family and for optional debugfs-only add-ons.
- Acts as the build-time manifest that ties the generic ptdump walker to architecture-specific flag tables and auxiliary dumps.

## Important APIs/Data Structures
- Always builds `ptdump.o`.
- Selects `shared.o`, `8xx.o`, or `book3s64.o` according to architecture configuration, and conditionally adds `bats.o`, `segment_regs.o`, and `hashpagetable.o` when `CONFIG_PTDUMP_DEBUGFS` or hash-MMU settings are enabled.

## Control Flow
- Kbuild evaluates the active `CONFIG_*` symbols and chooses one flag-decoder object plus optional debugfs helpers.
- The Makefile explicitly keeps hash-page-table dumping behind `CONFIG_PPC_64S_HASH_MMU` and debugfs gating, so radix-only kernels do not carry that code.

## Dependencies
- Depends on Kbuild symbol evaluation and on each referenced source file exporting the interfaces expected by the rest of the ptdump stack.

## Integration Points
- This file is the integration point between the architecture MM configuration and the ptdump debug/reporting feature set.
- Misconfiguration here would show up as unresolved `pg_level` symbols or missing debugfs files rather than a logic bug in the walker itself.

## Risks
- The ptdump subsystem expects exactly one architecture-specific `pg_level` provider; adding multiple or none would break linkage or runtime decoding.
- Feature-gating mistakes can accidentally expose unsupported debugfs files on MMU families that cannot interpret the data correctly.

## Test/Build Signals
- The `obj-*` lines are themselves the build signals: they show exactly which configurations pull each object into the kernel.
- There are no tests here; the main validation is successful linkage and presence or absence of the expected debugfs files.
