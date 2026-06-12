# Research: sources/linux/drivers/net/ethernet/intel/e1000e/manage.h

## Purpose

`manage.h` declares the generic e1000e manageability API and defines constants for firmware mode detection, DHCP-cookie handling, VLAN filter indexing, host-interface command signaling, and AMT signature validation.

## Important APIs and Data Structures

- Public functions are `e1000e_check_mng_mode_generic`, `e1000e_enable_tx_pkt_filtering`, `e1000e_mng_write_dhcp_info`, and `e1000e_enable_mng_pass_thru`.
- `enum e1000_mng_mode` defines management modes: none, ASF, pass-through, IPMI, and host-interface only.
- FWSM and FACTPS constants identify management mode and management clock gating.
- DHCP-cookie constants define cookie length, host-interface offset, command timeout, transmit payload command ID, parsing status, and VLAN status.
- Host-interface control bits define `E1000_HICR_EN`, `E1000_HICR_C`, `E1000_HICR_SV`, and firmware reset bits.
- `E1000_IAMT_SIGNATURE` validates the Intel AMT cookie signature.

## Control Flow

This header has no executable control flow. Its constants are consumed by `manage.c` to branch on firmware mode, wait for host-interface command completion, validate DHCP cookie metadata, and signal firmware that a command is ready.

## Dependencies

The header assumes `struct e1000_hw` and e1000e integer typedefs are visible before inclusion. Some constants are paired with structures and limits defined in common driver headers, such as host-interface memory sizing and management command/cookie structures.

## Integration Points

- `manage.c` implements all declared functions.
- Device-specific code can use `e1000e_check_mng_mode_generic` directly or provide a generation-specific check using the same FWSM concepts.
- Driver flows that need management pass-through or Tx packet filtering include this header for the public API.
- VLAN filter shift/mask constants are shared with management packet filtering behavior.

## Risks

- Incorrect mode masks or shifts cause false management-mode detection.
- DHCP cookie offsets and lengths are firmware ABI values; changing them breaks packet filtering and command exchange.
- HICR bit definitions control firmware command handoff and reset behavior, so mistakes can hang or mis-signal the management engine.
- The enum values are encoded into register/NVM comparisons in `manage.c`; reordering would be unsafe.

## Test and Build Signals

- Primary signal is clean compilation of `manage.c` and any users of the management API.
- Runtime signals include correct behavior with AMT/manageability enabled and disabled, successful DHCP info writes, and correct pass-through decisions.
- Firmware-facing regressions usually appear as command timeouts, disabled Tx filtering in managed mode, or loss of management connectivity during driver state changes.
