# Research: sources/linux/drivers/bcma/bcma_private.h

## Purpose

`bcma_private.h` is the internal coordination header for the BCMA subsystem. It centralizes logging macros, forward declarations, and conditional prototypes/stub implementations for host backends and per-core helper drivers.

## Important APIs/Data Structures

- Logging macros: `bcma_err`, `bcma_warn`, `bcma_info`, `bcma_debug`.
- Forward declaration `struct bcma_bus`.
- Prototype groups for:
  - bus core (`bcma_init_bus`, `bcma_bus_register`, suspend/resume hooks)
  - scanning and SPROM
  - chipcommon, PMU, chipcommon-B
  - flash helpers (`bcma_pflash_init`, `bcma_sflash_init`, `bcma_nflash_init`)
  - host backends (`bcma_host_soc_register_driver`, host PCI init/exit)
  - PCI/PCIe core helpers
  - MIPS, GMAC common, and GPIO drivers
- Conditional inline stubs provide no-op or diagnostic behavior when optional support is disabled.

## Control Flow

- There is no runtime algorithm here; the header shapes compile-time behavior.
- For enabled options, callers bind to real implementations in the sibling `.c` files.
- For disabled options, inline stubs either return a benign default, `-ENOTSUPP`, or warn when a path should not be used in the current configuration.

## Dependencies

- Includes the public BCMA definitions from `<linux/bcma/bcma.h>`.
- Relies on Kconfig symbols such as `CONFIG_BCMA_PFLASH`, `CONFIG_BCMA_DRIVER_MIPS`, and `CONFIG_BCMA_HOST_SOC`.

## Integration Points

- Every listed BCMA `.c` file includes this header, so it is the central internal API contract.
- The stub strategy allows higher-level initialization code to call optional helpers unconditionally and rely on build-time selection to choose the behavior.

## Risks

- Prototype/stub drift is a key maintenance risk: if a real implementation changes signature or semantics without updating the header, consumers will miscompile or misbehave.
- Some stubs only warn instead of failing hard, which is pragmatic but can hide configuration mistakes until runtime.

## Test/Build Signals

- Header correctness is validated indirectly by successful compilation of the BCMA subsystem under multiple config combinations.
- The presence of stubbed return values like `-ENOTSUPP` documents expected runtime behavior when optional features are disabled.
