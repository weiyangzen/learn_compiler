# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-pcsx-defs.h

## Purpose
This header defines the Octeon PCS register interface for SGMII/1000BASE-X style links. It combines family-aware address computation helpers with 64-bit unions describing autonegotiation, link state, error interrupts, SerDes polarity, and MAC/PHY mode control.

## Important APIs/data structures
- `static inline uint64_t CVMX_PCSX_*_REG(offset, block_id)`: address calculators for each PCS subregister. They switch on `cvmx_get_octeon_family()` and choose different block strides, notably `0x20000` for most families and `0x4000` for CN68XX.
- Key address helpers include `ANX_ADV_REG`, `ANX_LP_ABIL_REG`, `ANX_RESULTS_REG`, `INTX_EN_REG`, `INTX_REG`, `MRX_CONTROL_REG`, `MRX_STATUS_REG`, `RXX_STATES_REG`, `RXX_SYNC_REG`, `SGMX_AN_ADV_REG`, `SGMX_LP_ADV_REG`, `TXX_STATES_REG`, and `TX_RXX_POLARITY_REG`.
- `union cvmx_pcsx_mrx_control_reg`: main control register with reset, loopback, speed bits, autonegotiation enable/restart, duplex, and unidirectional mode.
- `union cvmx_pcsx_mrx_status_reg`: status/capability register covering link status, autonegotiation complete/ability, remote fault, extended status, and supported speeds.
- `union cvmx_pcsx_anx_*` and `sgmx_*`: advertise and partner-ability registers for 1000BASE-X and SGMII autonegotiation.
- `union cvmx_pcsx_intx_en_reg` and `intx_reg`: interrupt masks/status for link speed change, transmit/receive faults, bad sync, lock loss, autonegotiation errors, and optional debug sync on some families.
- `union cvmx_pcsx_miscx_ctl_reg`, `rxx_states_reg`, `txx_states_reg`, and `tx_rxx_polarity_reg`: mode selection, sampling point, state-machine exposure, and lane-polarity control.

## Control flow
This file embeds both address-selection control flow and the hardware state machine surfaces:
1. Caller chooses a logical PCS lane via `offset` and a block via `block_id`.
2. The inline helper dispatches on Octeon family to compute the correct CSR address for that lane/block combination.
3. Software programs `MRX_CONTROL`, autonegotiation advertisement registers, and `MISCX_CTL` to select SGMII/1000BASE-X and loopback/MAC-PHY mode.
4. Runtime status is observed through `MRX_STATUS`, `ANX_RESULTS`, `RXX_*`, `TXX_*`, and interrupt/status registers.
5. Fault recovery can toggle reset, restart autonegotiation, adjust polarity, or inspect logic-analyzer/debug state.

## Dependencies
- Requires `cvmx_get_octeon_family()`, family constants such as `OCTEON_CN68XX`, `OCTEON_FAMILY_MASK`, and `CVMX_ADD_IO_SEG`, all defined outside this file.
- Requires `uint64_t` and `__BIG_ENDIAN_BITFIELD`.
- Assumes the caller passes valid lane offsets and block identifiers for the target MAC/PCS topology.

## Integration points
- Ethernet MAC bring-up code uses the address helpers and control/status unions to initialize per-port PCS blocks.
- Link-management code integrates with autonegotiation advertisement, results, and interrupt-state registers.
- Board-specific SerDes tuning or wiring quirks integrate through `TX_RXX_POLARITY_REG` and `MISCX_CTL_REG`.
- Diagnostics use the logic-analyzer register, state registers, and interrupt bits for link-failure triage.

## Risks
- Family-specific address stride changes are hidden inside helpers, so any code that bypasses them risks accessing the wrong block layout on CN68XX.
- Several unions have family-specific variants with different interrupt-bit availability, so code must not assume every field exists on every chip.
- The file exposes many raw state-machine fields (`an_st`, `rx_st`, `ord_st`, sync bits) without helper abstractions, which can invite fragile polling logic.
- Incorrect mode selection between SGMII and 1000BASE-X related controls can produce links that partially train but never pass traffic.

## Test/build signals
- Build signal: this header needs the full Octeon platform headers because its inline functions reference family helpers and constants directly.
- Test signal: link bring-up should validate that `ANX_RESULTS_REG.link_ok`, `MRX_STATUS_REG.lnk_st`, and negotiated speed/duplex fields match expected wiring.
- Test signal: interrupt tests should cover link-speed changes, sync loss, and autonegotiation faults because those are the main observable fault channels.
- Test signal: on systems spanning multiple Octeon families, address readback tests are important to catch stride-selection regressions in the inline helpers.
