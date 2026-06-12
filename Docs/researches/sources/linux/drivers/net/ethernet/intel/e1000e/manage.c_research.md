# Research: sources/linux/drivers/net/ethernet/intel/e1000e/manage.c

## Purpose

`manage.c` implements generic manageability support for e1000e devices. It detects management mode, decides whether transmit packet filtering should be active for AMT/DHCP traffic, writes DHCP payload commands through the host interface, and determines whether management pass-through should keep the interface enabled for firmware traffic.

## Important APIs and Data Structures

- `e1000e_check_mng_mode_generic` reads `FWSM` and identifies Intel AMT manageability mode.
- `e1000e_enable_tx_pkt_filtering` reads the manageability DHCP cookie from `E1000_HOST_IF`, validates checksum/signature, and sets `hw->mac.tx_pkt_filtering`.
- `e1000e_mng_write_dhcp_info` writes DHCP data and a command header to the host interface and signals firmware through `HICR`.
- `e1000e_enable_mng_pass_thru` checks `MANC`, `FWSM`, `FACTPS`, and sometimes NVM bits to decide if management traffic should pass through.
- Internal helpers include `e1000_calculate_checksum`, `e1000_mng_enable_host_if`, `e1000_mng_write_cmd_header`, and `e1000_mng_host_if_write`.
- Data structures used include `struct e1000_host_mng_dhcp_cookie` and `struct e1000_host_mng_command_header` through fields in `struct e1000_hw`.

## Control Flow

Before any host-interface command, `e1000_mng_enable_host_if` verifies that `hw->mac.arc_subsystem_valid` is set, checks `HICR.EN`, and waits for any previous command bit `HICR.C` to clear. Packet filtering first assumes filtering is enabled, exits disabled if management mode is absent or host interface cannot be enabled, reads the DHCP cookie, validates checksum and AMT signature, and finally disables filtering only when the cookie is valid and parsing is not requested.

DHCP payload writes build a command header, enable the host interface, write payload bytes at the header-sized offset with dword alignment handling, write the checksummed header, and set `HICR.C` to notify firmware. Pass-through detection first requires TCO receive enable in `MANC`, then checks either FWSM mode and `FACTPS`, NVM management mode for 82574/82583, or SMBus-without-ASF fallback.

## Dependencies

The file includes `e1000.h` and relies on register access macros, `E1000_READ_REG_ARRAY`, `E1000_WRITE_REG_ARRAY`, delay primitives, NVM reads, and management constants declared in `manage.h` and common headers. It depends on hardware fields in `struct e1000_hw`, especially `hw->mac.ops.check_mng_mode`, `hw->mac.arc_subsystem_valid`, `hw->mac.tx_pkt_filtering`, `hw->mac.has_fwsm`, `hw->mac.type`, and `hw->mng_cookie`.

## Integration Points

- Device-specific MAC operations provide `check_mng_mode`, and generic/device-specific code calls `e1000e_enable_tx_pkt_filtering` to decide Tx filtering behavior.
- DHCP command writes integrate with firmware through the host-interface memory window and `HICR`.
- Pass-through decisions affect interface shutdown/reset/power behavior where management traffic must remain available.
- Constants and prototypes are exposed by `manage.h` for use across e1000e code.

## Risks

- Host-interface writes are alignment-sensitive and bounded by `E1000_HI_MAX_MNG_DATA_LENGTH`; wrong offset/length handling can corrupt firmware command memory.
- The cookie validation intentionally treats invalid checksum/signature as filtering enabled; changing that policy can leak management packets to the host path.
- `arc_subsystem_valid`, `HICR.EN`, and command completion bits are firmware-dependent; timeout handling must remain conservative.
- Pass-through mode varies by hardware generation and firmware state; incorrect detection can break AMT/IPMI/SMBus traffic or keep hardware powered unexpectedly.

## Test and Build Signals

- Build signal is successful compilation against `manage.h` and common management structures.
- Runtime signals include correct AMT mode detection, DHCP payload delivery to firmware, no host-interface command timeouts, and expected Tx packet filtering behavior with valid and invalid DHCP cookies.
- Useful validation includes systems with and without AMT firmware, 82574/82583 NVM management mode, pass-through enabled/disabled cases, and checking logs for host-interface command errors.
