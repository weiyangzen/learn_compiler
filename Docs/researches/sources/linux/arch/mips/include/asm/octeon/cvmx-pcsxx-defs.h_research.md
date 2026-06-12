# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-pcsxx-defs.h

## Purpose
This header defines the Octeon PCS interface for XAUI/10Gb-class links. It supplies family-aware CSR address helpers plus typed 64-bit unions for lane sync/lock state, 10G status, link faulting, interrupt control, speed abilities, and polarity/swap controls.

## Important APIs/data structures
- `static inline uint64_t CVMX_PCSXX_*_REG(block_id)`: address calculators for 10G PCS registers. They switch on Octeon family and use a larger per-block stride (`0x8000000`) on CN52XX/CN56XX/CN61XX/CN63XX/CN66XX and a smaller one (`0x1000000`) on CN68XX.
- Address helpers cover `CONTROL1`, `CONTROL2`, `STATUS1`, `STATUS2`, `SPD_ABIL`, `10GBX_STATUS`, `BIT_LOCK_STATUS`, `RX_SYNC_STATES`, `TX_RX_STATES`, `TX_RX_POLARITY`, `MISC_CTL`, `INT_EN`, `INT`, `LOG_ANL`, and `BIST_STATUS`.
- `union cvmx_pcsxx_control1_reg`: top-level reset/loopback/low-power/speed-select register.
- `union cvmx_pcsxx_status1_reg` and `status2_reg`: report receive link, local/remote faulting, and 10G media capabilities.
- `union cvmx_pcsxx_10gbx_status_reg`, `bit_lock_status_reg`, `rx_sync_states_reg`, and `tx_rx_states_reg`: expose per-lane synchronization, alignment, bad-symbol, and termination/alignment state.
- `union cvmx_pcsxx_int_en_reg` and `int_reg`: interrupt enable/status for transmit fault, receive bad state, sync bad, bit-lock loss, sync loss, alignment loss, and optional debug sync.
- `union cvmx_pcsxx_misc_ctl_reg` and `tx_rx_polarity_reg`: control XAUI mode enable, GMX interaction, lane swaps, and polarity inversion, with restricted variants on early CN52xx revisions.

## Control flow
The main executable logic is the family-based address selection:
1. Caller chooses a PCS block.
2. The inline helper selects the correct per-block stride for the running Octeon family and returns the final CSR address.
3. Software configures reset, speed, and loopback via `CONTROL1`/`CONTROL2`, then enables XAUI and any swap/polarity adjustments through `MISC_CTL` and `TX_RX_POLARITY`.
4. Runtime monitoring uses `STATUS1/2`, `10GBX_STATUS`, lane lock/sync registers, and interrupt status to determine link health and alignment.
5. Fault handling can reset the PCS, retrain via control changes, or diagnose per-lane failures from the detailed state registers.

## Dependencies
- Requires `cvmx_get_octeon_family()`, `CVMX_ADD_IO_SEG`, and Octeon family constants.
- Requires `uint64_t` and `__BIG_ENDIAN_BITFIELD`.
- Assumes block numbering matches the board’s 10G MAC/PCS topology.

## Integration points
- 10G MAC/XAUI bring-up code uses these helpers to program and validate each PCS block.
- Link diagnostics and recovery integrate heavily with the interrupt/status and lane-state unions.
- Board-specific lane routing or polarity quirks integrate through `MISC_CTL` and `TX_RX_POLARITY`.
- Manufacturing or low-level health checks can use `BIST_STATUS` and `LOG_ANL` for basic validation and debug capture.

## Risks
- Like `cvmx-pcsx-defs.h`, family-specific address strides are critical; using a cached assumption across chip families will misaddress the hardware.
- Some unions expose revision-specific variants (`cn52xx`, `cn52xxp1`) with fewer bits, so software that assumes the richer layout may read garbage on early silicon.
- Lane-state registers are low-level and easy to misinterpret without external PCS state-machine knowledge, especially when distinguishing sync loss from alignment loss or term errors.
- Polarity and lane-swap controls are powerful but dangerous; incorrect settings can leave the link electrically active but logically unusable.

## Test/build signals
- Build signal: the inline helpers require the broader Octeon platform header environment and will fail in isolation.
- Test signal: successful 10G bring-up should show `STATUS1.rcv_lnk`, `10GBX_STATUS.alignd`, and per-lane bit-lock/sync bits asserted.
- Test signal: interrupt coverage should include transmit faults, bad receive states, bit-lock loss, and alignment loss because those are the principal error channels defined here.
- Test signal: family-cross testing is important because the primary logic in this file is address derivation, not just bitfield declaration.
