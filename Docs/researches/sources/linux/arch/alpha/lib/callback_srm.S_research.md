# Research: sources/linux/arch/alpha/lib/callback_srm.S

## Purpose
Implements SRM firmware callback wrappers for Alpha. It provides assembly trampolines that translate Linux calls into SRM Console Routine Block dispatches when SRM is active, and safe `-1` stubs otherwise.

## Important APIs/Data Structures
- Dispatch/fixup entry points: `srm_dispatch`, `srm_fixup`.
- Generated callback wrappers from `CALLBACK(NAME, CODE, ARG_CNT)`, such as `callback_puts`, `callback_open`, `callback_getenv`, `callback_setenv`, and `callback_save_env`.
- Data symbols: `__alpha_using_srm`, `__callback_init_done`, weak aliases `alpha_using_srm`, `callback_init_done`.
- Exported symbols: `callback_getenv`, `callback_setenv`, `callback_save_env`.

## Control Flow
Each wrapper loads its metadata word and branches into `srm_dispatch`. That dispatcher checks `alpha_using_srm` in generic builds, fetches the HWRPB console routine block, repacks arguments to match SRM's calling convention, and jumps directly to the SRM procedure descriptor. `srm_fixup` similarly enters the SRM fixup descriptor. When SRM support is absent or disabled, the wrappers and fixup return `-1`.

## Dependencies
- `asm/console.h` for callback operation codes and firmware definitions.
- HWRPB global pointer and Alpha SRM/generic build configuration macros.
- Linux export machinery for selected callbacks.

## Integration Points
- Console and firmware support code can call the generated `callback_*` functions without hard-coding SRM dispatch details.
- Boot/header code can inspect the weak globals indicating SRM availability and callback init state.

## Risks
- Firmware calling convention handling is entirely manual, so register packing bugs would surface as opaque SRM failures.
- The dual behavior between SRM-enabled and stubbed builds can hide unsupported-runtime issues until firmware services are needed.
- Only a subset of callbacks is exported, so in-tree callers must match those visibility decisions.

## Test/Build Signals
- Build success depends on assembly against SRM console definitions.
- Runtime evidence is successful SRM environment access and console operations on SRM-based Alpha systems.
