# Research: sources/linux/arch/arm/nwfpe/Makefile

## Purpose
This Makefile fragment defines how the NetWinder floating-point emulator is built and which source files participate depending on configuration.

## Important APIs/Data Structures
- `obj-$(CONFIG_FPE_NWFPE) += nwfpe.o` turns the emulator on when configured.
- `nwfpe-y` lists the baseline object set: state management, opcode dispatch, CPDO/CPDT/CPRT handlers, module glue, SoftFloat core, and assembly entry code.
- `nwfpe-$(CONFIG_FPE_NWFPE_XP)` adds `extended_cpdo.o` when extended-precision support is enabled.
- For Clang builds, `CFLAGS_softfloat.o += -mllvm -replexitval=never` works around optimizer behavior that would otherwise emit undesirable 64-bit division helpers in `float64_rem()`.

## Control Flow
- Kbuild selects the aggregate object list from `nwfpe-y` plus optional `nwfpe-*` additions according to configuration.
- The Clang-specific flag is applied only when `CONFIG_CC_IS_CLANG` is true.

## Dependencies
- Depends on the Kbuild system and every `.c`/`.S` source listed in this work item except headers.
- Configuration gates are `CONFIG_FPE_NWFPE`, `CONFIG_FPE_NWFPE_XP`, and `CONFIG_CC_IS_CLANG`.

## Integration Points
- Defines the build-time composition of the emulator that plugs into ARM undefined-instruction handling.
- Ensures the entry stub, dispatchers, and SoftFloat implementation are linked into a single `nwfpe.o` aggregate.

## Risks
- Missing an object here can break the emulator at link time or silently drop a feature such as extended precision.
- The Clang workaround is narrow but important; removing it may reintroduce problematic helper-call generation.
- Since the code is config-gated, uncommon build combinations can rot.

## Test/Build Signals
- The main build signal is successful construction of `nwfpe.o` for GCC and Clang, with and without extended precision.
- Runtime validation is successful FP emulation via the undefined-instruction path.
- No tests are defined in the Makefile itself.

