# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-rst-defs.h

## Purpose
`cvmx-rst-defs.h` describes the reset-controller CSR block for Octeon chips, including boot strap status, soft reset knobs, PCIe/per-port reset control, and power gating state.

## Important APIs/data structures
- Address macros cover boot/reset CSRs such as `CVMX_RST_BOOT`, `CVMX_RST_CFG`, `CVMX_RST_DELAY`, `CVMX_RST_CTLX()`, `CVMX_RST_INT`, `CVMX_RST_PP_POWER`, `CVMX_RST_SOFT_PRSTX()`, and `CVMX_RST_SOFT_RST`.
- `union cvmx_rst_boot` exposes boot-strap latched state including boot source, multipliers, ROM/JTAG disable bits, and chipkill-related flags.
- `union cvmx_rst_ctlx` represents per-link reset control/status for host/link/reset-driver sequencing.
- `union cvmx_rst_cfg`, `cvmx_rst_delay`, and `cvmx_rst_soft_rst` govern BIST clear behavior and reset timing.
- `union cvmx_rst_int`, `cvmx_rst_ocx`, and `cvmx_rst_pp_power` expose interrupt and power/reset state, with family-specific layouts such as `cn70xx`.

## Control flow
- There is no inline code here; platform reset code uses these unions to decode boot-time state and to drive reset sequences by writing the control registers.
- A typical path is: inspect `RST_BOOT`, program delays/configuration, assert/deassert link or soft resets via `RST_CTLX` / `RST_SOFT_*`, then watch status bits like `rst_done`.

## Dependencies
- Requires `CVMX_ADD_IO_SEG()` to form CSR addresses.
- Relies on shared integer types and `__BIG_ENDIAN_BITFIELD`.

## Integration points
- Used by board bring-up, PCIe host/device initialization, watchdog/reboot paths, and low-level power management.
- Pairing with `cvmx_write_csr()` / `cvmx_read_csr()` is expected; the header only supplies typed views.

## Risks
- Reset and power CSRs are inherently high-impact; writing the wrong bit can reset links, power-gate cores, or reboot the chip.
- Some unions have model-specific sublayouts; consumers must select the correct view for `CN70XX` and related variants.
- Boot multiplier and boot-source fields are descriptive, not necessarily writable control points; misusing them as configuration can be misleading.

## Test/build signals
- Header-only register map, so build signals are inclusion and type resolution only.
- Practical validation requires hardware reset exercises or platform init code paths that consume these definitions.
- No build or reset validation was run as part of this documentation task.
