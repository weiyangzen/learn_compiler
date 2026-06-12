# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-pescx-defs.h

## Purpose
This header defines the CSR map and bitfield layout for the older PESC PCIe controller block. It serves the same role as the PEM definitions but for a different Octeon PCIe block, including compatibility variants for specific chip revisions such as `cn52xxp1`.

## Important APIs/data structures
- `CVMX_PESCX_*` macros compute the PESC CSR addresses per `block_id`, including config, BAR, interrupt, debug, and translation-window registers.
- `union cvmx_pescx_ctl_status` and `cvmx_pescx_ctl_status2` hold link-enable, lane-swap, QLM configuration, bus/device numbering, and error-policy fields.
- `union cvmx_pescx_cfg_rd` and `cvmx_pescx_cfg_wr` represent config-space access commands/results.
- `union cvmx_pescx_bist_status` and `cvmx_pescx_bist_status2` expose memory-array and datapath self-test status, with explicit revision-specific layouts.
- `union cvmx_pescx_dbg_info` and `cvmx_pescx_dbg_info_en` encode detailed fault causes and which ones should raise interrupts.
- `union cvmx_pescx_p2n_bar*` and `cvmx_pescx_p2p_barx_{start,end}` define inbound/outbound address translation windows.
- `union cvmx_pescx_tlp_credits` reports transaction-layer flow-control credits.

## Control flow
This file has no functions. Typical consumer flow is:
1. Select a PESC block and program `CTL_STATUS` / `CTL_STATUS2`.
2. Configure native/peer BAR windows via the `P2N` and `P2P` unions.
3. Trigger config transactions through `CFG_RD` / `CFG_WR`.
4. Enable and inspect `INT_ENB`, `DBG_INFO_EN`, and `INT_SUM` for error handling.
5. Check BIST and diagnostic state during initialization or low-level debug.

## Dependencies
- Relies on `CVMX_ADD_IO_SEG` and the standard Octeon CSR access environment.
- Uses `uint64_t` and `__BIG_ENDIAN_BITFIELD`.
- Depends on callers to supply model-awareness when choosing the `s` layout versus revision-specific structs like `cn52xxp1`.

## Integration points
- Used by Octeon PCIe initialization and host/endpoint support code that targets PESC-backed chips.
- Interacts with generic CSR access helpers and with board code that supplies lane, bus, and BAR topology.
- Closely paired with interrupt handlers and link-management code that decode `DBG_INFO` and `INT_SUM`.

## Risks
- The file contains several silicon-variant sub-structs; choosing the generic view on an incompatible part can misread status bits.
- Address macros differ materially from PEM spacing, so code cannot safely treat PEM and PESC blocks as interchangeable.
- Reserved fields dominate most registers, making blind read-modify-write patterns dangerous.
- Link and error bits are low-level hardware controls; misprogramming them can break enumeration or hide faults.

## Test/build signals
- Build signal: successful inclusion proves the target code has the shared Octeon type and endianness environment.
- Runtime signal: valid config-space access, stable link state, and sensible debug/BIST summaries indicate the definitions align with the hardware.
- Regression signal: if PCIe bring-up fails only on older PESC-based parts, this header’s revision-specific field interpretations are a likely check point.
