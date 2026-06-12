# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_ptp_hw.c

## Purpose

This file implements the low-level Precision Time Protocol hardware support for the Intel ice driver. It programs PHC source timers, PHY timers, Tx timestamp memory, clock increment values, one-step timestamping support, Vernier/offset calibration, CGU pin descriptions, and DPLL state queries across multiple hardware families: E810, E82x, E825/ETH56G, and E830.

## Important APIs/Data Structures

- CGU pin description tables such as `ice_e810t_sfp_cgu_inputs`, `ice_e810t_qsfp_cgu_outputs`, `ice_e823_si_cgu_inputs`, and `ice_e823_zl_cgu_outputs` map board pins to DPLL pin types and supported frequencies.
- Generic exported entry points include `ice_ptp_init_hw`, `ice_ptp_init_phc`, `ice_ptp_init_time`, `ice_ptp_write_incval`, `ice_ptp_write_incval_locked`, `ice_ptp_adj_clock`, `ice_read_phy_tstamp`, `ice_clear_phy_tstamp`, `ice_get_phy_tx_tstamp_ready`, and `ice_check_phy_tx_tstamp_ready`.
- Timer command helpers convert `enum ice_ptp_tmr_cmd` into source and port register encodings via `ice_ptp_tmr_cmd_to_src_reg` and `ice_ptp_tmr_cmd_to_port_reg`.
- ETH56G support is built around sideband queue register access through `ice_write_phy_eth56g`, `ice_read_phy_eth56g`, `ice_write_port_eth56g`, `ice_read_port_eth56g`, register-width helpers for 40-bit and 64-bit values, and resource addressing through `eth56g_phy_res`.
- E82x support includes quad message helpers, PHY timer start/stop paths, Vernier calibration setup, Tx/Rx offset programming, and offset-ready clearing.
- E810/E830 support uses lower-level PHY or direct PHC register access for family-specific timestamp memory, SMA/SDP control, and command execution.

## Control Flow

- Hardware setup starts in `ice_ptp_init_hw`, which inspects `hw->mac_type` and initializes the `hw->ptp` layout for the correct family.
- PHC initialization enters `ice_ptp_init_phc`, enables the owned source clock, clears auxiliary event status, then dispatches to `ice_ptp_init_phc_e810`, `ice_ptp_init_phc_e82x`, `ice_ptp_init_phc_e825c`, or E830 direct setup.
- Time initialization and frequency updates follow the same broad pattern: write GLTSYN source shadow registers, write PHY-family shadow registers, then call `ice_ptp_tmr_cmd` to prepare source and port commands and execute `GLTSYN_CMD_SYNC`.
- `ice_ptp_tmr_cmd` first calls `ice_ptp_src_cmd`, then programs all PHY ports through `ice_ptp_port_cmd`, and finally triggers the synchronous command with `ice_ptp_exec_tmr_cmd`.
- Timestamp read/clear/status functions are dispatch wrappers. They select E810, E830, E82x, or ETH56G helpers based on `hw->mac_type` and return `-EOPNOTSUPP` for unsupported hardware.
- CGU/DPLL control is table and firmware-query driven. Pin metadata is selected by device ID and CGU part number, while live DPLL status comes from `ice_aq_get_cgu_dpll_status`.

## Dependencies

- Local headers `ice_common.h`, `ice_ptp_hw.h`, and `ice_ptp_consts.h` provide register helpers, declarations, constants, and hardware capability structures.
- Register I/O depends on ice primitives such as `rd32`, `wr32`, `ice_flush`, field macros, GLTSYN register macros, and firmware/admin-queue helpers.
- ETH56G PHY access depends on sideband queue messaging through `ice_sbq_rw_reg` and `struct ice_sbq_msg_input`.
- CGU and DPLL integration depends on Linux DPLL types, firmware topology identifiers, and admin queue calls such as `ice_aq_get_netlist_node` and `ice_aq_get_cgu_dpll_status`.
- Concurrency protection uses the hardware PTP semaphore registers and the adapter `ptp_gltsyn_time_lock` spinlock for GLTSYN command execution.

## Integration Points

- Higher-level PTP clock code calls the exported generic APIs to initialize, adjust, discipline, and read timestamp state without knowing the underlying PHY family.
- PHY timer and source timer synchronization is a cross-device contract: source GLTSYN state and all PHY timer shadow registers must be prepared before executing the sync command.
- Tx timestamp consumers rely on `ice_get_phy_tx_tstamp_ready`, `ice_read_phy_tstamp`, and `ice_clear_phy_tstamp` to manage hardware timestamp memory safely.
- DPLL and SyncE code use CGU helper APIs to expose pin names, pin types, supported frequencies, recovered-clock pin locations, output state capabilities, and lock state.
- E825/ETH56G code integrates with sideband queue command definitions from `ice_sbq_cmd.h` to reach PHY and CGU-side devices that are not directly memory mapped.

## Risks

- Register programming is highly family-specific. Using E810 command encodings on E82x/ETH56G ports, or vice versa, can leave PHY timers desynchronized from the source timer.
- Timer operations depend on a strict shadow-write then sync-command sequence. Missing one PHY port, leaving stale commands on other ports, or skipping `ICE_PTP_NOP` in single-port commands can produce unintended timer changes.
- Timestamp memory clear paths assume callers only clear indices reported ready. Clearing unread or invalid indices may discard timestamps or confuse memory-status tracking.
- 40-bit and 64-bit register helpers encode split-register layout assumptions. Incorrect low/high register pairing would corrupt timestamps, timer increments, or offsets.
- Multi-function devices require correct primary-PF handling and semaphore use. Lock failures or missing unlocks can block PTP updates across functions.
- CGU pin tables are board-specific. Wrong device ID or CGU part-number matching would expose incorrect DPLL pins and capabilities to userspace.

## Test/Build Signals

- Build signal: successful compilation of `ice_ptp_hw.c` with `ice_ptp_hw.h`, `ice_ptp_consts.h`, and the sideband queue declarations checks most type, macro, and family-dispatch contracts.
- Runtime initialization signal: `ice_ptp_init_hw` followed by `ice_ptp_init_phc` should enable the owned GLTSYN source clock and complete family-specific setup without `-EOPNOTSUPP` or sideband queue failures.
- Clock-control signal: `ice_ptp_init_time`, `ice_ptp_write_incval`, and `ice_ptp_adj_clock` should keep PHC and PHY timers synchronized after command execution.
- Timestamp signal: Tx timestamp ready bits should lead to successful `ice_read_phy_tstamp` and `ice_clear_phy_tstamp` cycles with no stale ready bits left behind.
- DPLL signal: CGU helpers should return nonzero pin counts and stable pin metadata for supported E810/E823/E825 devices, and `ice_get_cgu_state` should translate firmware lock bits into Linux DPLL lock statuses.
