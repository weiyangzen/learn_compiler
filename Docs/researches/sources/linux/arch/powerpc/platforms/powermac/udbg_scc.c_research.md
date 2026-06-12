# Research: sources/linux/arch/powerpc/platforms/powermac/udbg_scc.c

## Purpose
This file implements a PowerMac early debug console on the Zilog SCC serial hardware. It discovers the SCC channel from the device tree, maps its registers, programs a basic serial mode, and publishes `udbg` callbacks.

## Important APIs/Data Structures
- `udbg_scc_init(int force_scc)`: discovers and initializes the SCC-backed debug console.
- `udbg_scc_putc()`, `udbg_scc_getc_poll()`, and `udbg_scc_getc()`: byte-level console operations.
- `udbg_init_pmac_realmode()`: 64-bit real-mode fallback that uses fixed SCC MMIO addresses and raw accessors.
- `scc_inittab[]`: register/value pairs used to program the SCC into a simple async serial mode.
- Global mapped register pointers `sccc` and `sccd`.

## Control Flow
- `udbg_scc_init()`:
  - Finds the `escc` node and its parent `macio`.
  - Checks `linux,stdout-path` to prefer the Open Firmware-selected SCC channel, unless `force_scc` allows fallback.
  - Computes the final MMIO address by combining the ESCC local register offset with the parent PCI assigned address.
  - Calls `pmac_call_feature(PMAC_FTR_SCC_ENABLE, ...)` to enable and lock the serial port for xmon/debug use.
  - Maps the control/data registers, resets the selected SCC side, and chooses a baud divisor either from firmware-programmed registers or from machine compatibility heuristics.
  - Writes the initialization table and exports the `udbg` callbacks.
  - Emits a `"Hello World !"` string as a minimal liveness check.
- Transmit and receive helpers busy-wait on `SCC_TXRDY` and `SCC_RXRDY`.
- On `CONFIG_PPC64`, `udbg_init_pmac_realmode()` bypasses normal mappings and installs a real-mode-safe putc path using `real_readb()` and `real_writeb()`.

## Dependencies
- Open Firmware tree queries, MMIO mapping, and PowerMac feature control.
- Global `udbg` interface and optional 64-bit real-mode serial accessors.
- Machine compatibility checks to decide default baud settings.

## Integration Points
- Replaces global `udbg` callbacks with SCC-based implementations.
- Uses firmware-selected stdout routing when available, which aligns early Linux debugging with OF console expectations.
- Provides a real-mode output path for 64-bit low-level contexts where standard MMIO helpers are not appropriate.

## Risks
- Serial setup is tightly tied to Apple `mac-io` layout assumptions and channel naming.
- The initialization sequence busy-waits heavily and assumes the SCC is responsive; failures fall through silently after the `bail` path.
- The hard-coded real-mode addresses are platform specific and only safe on the expected G5-class systems.

## Test/Build Signals
- Real-mode support is only built on `CONFIG_PPC64`.
- There are no explicit tests; successful build plus visible `"Hello World !"` output during init are the main runtime signals.
- The file's value is almost entirely in early boot/debug scenarios, not normal feature tests.
