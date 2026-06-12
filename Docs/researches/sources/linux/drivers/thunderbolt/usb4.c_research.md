# Research: sources/linux/drivers/thunderbolt/usb4.c

## Purpose
This file implements USB4-specific router, port, retimer, USB3, DisplayPort, and PCIe adapter operations for the Thunderbolt subsystem. It is the low-level register-operation layer used by the connection manager to configure USB4 routers, perform DROM/NVM access, manage sideband transactions, expose USB4 port devices, negotiate lane and bandwidth state, and program protocol-adapter features needed for tunneling.

## Important APIs and Data Structures
- Router operation helpers: `usb4_native_switch_op()`, `__usb4_switch_op()`, `usb4_switch_op()`, and `usb4_switch_op_data()` execute USB4 router opcodes through switch config registers or through `tb_cm_ops` proxy callbacks.
- Router setup APIs include `usb4_switch_setup()`, `usb4_switch_configuration_valid()`, `usb4_switch_read_uid()`, `usb4_switch_drom_read()`, `usb4_switch_set_wake()`, `usb4_switch_set_sleep()`, and `usb4_switch_credits_init()`.
- Router NVM APIs include `usb4_switch_nvm_sector_size()`, `usb4_switch_nvm_read()`, `usb4_switch_nvm_write()`, `usb4_switch_nvm_set_offset()`, `usb4_switch_nvm_authenticate()`, and `usb4_switch_nvm_authenticate_status()`.
- USB4 port APIs cover indexing, device registration, power-management configuration, xdomain marking, downstream reset, hotplug enable, sideband reads/writes, retimer enumeration, CLx/asymmetric-link support, lane margining, and retimer NVM operations.
- Protocol-adapter APIs include `usb4_usb3_port_*()` for USB3 bandwidth, `usb4_dp_port_*()` for DP bandwidth allocation mode and DPCD-facing coordination, and `usb4_pci_port_set_ext_encapsulation()` for PCIe extended encapsulation.
- Key data structures are `struct tb_switch`, `struct tb_port`, `struct usb4_port`, `struct tb_xdomain`, `struct usb4_port_margining_params`, and the local `struct retimer_info`.

## Control Flow
Router operations validate data length against `USB4_DATA_DWORDS`, optionally delegate to a connection-manager proxy, then fall back to native register sequencing: write metadata/data, set opcode and operation-valid bit, wait for completion, decode status, and read results. Router setup first discovers link type and capabilities from router config space, then enables USB3, PCIe, or internal xHCI behavior based on parent-router ports and ACPI tunnel policy.

Port control flows are split by target. USB4 port device creation is handled by `usb4_switch_add_ports()`, which finds USB4 null ports and calls `usb4_port_device_add()`, and teardown mirrors it with `usb4_switch_remove_ports()`. Sideband transactions write command fields into `PORT_CS_1`, poll pending completion, interpret no-response/response-code bits, and transfer payload through `PORT_CS_2` data dwords. Retimer operations build on this sideband primitive, including special retry behavior for `SET_INBOUND_SBTX` and chunked NVM access through `tb_nvm_read_data()`/`tb_nvm_write_data()`.

Bandwidth flows are handshake-oriented. USB3 bandwidth changes assert CM request on host USB3 downstream adapters, read consumed allocation, clamp requested values so consumed bandwidth is not removed, write scaled allocation registers, then clear CM request. DP bandwidth allocation mode validates the adapter is USB4 DP IN, programs CM/group/non-reduced-rate/granularity fields, writes allocated bandwidth into DP status, toggles CM acknowledge, and waits for the graphics-driver request bit to clear.

## Dependencies
The file depends heavily on `tb.h` and `sb_regs.h` for structures, register offsets, masks, adapter type tests, topology iterators, and sideband opcode definitions. It uses Linux kernel helpers for delays, timeouts, bit fields, runtime wake events, memory operations, and NVM chunk helpers. It calls Thunderbolt core APIs such as `tb_sw_read()`, `tb_sw_write()`, `tb_port_read()`, `tb_port_write()`, `tb_switch_wait_for_bit()`, `tb_port_get_link_*()`, `tb_port_set_link_width()`, `tb_port_wait_for_link_width()`, `tb_retimer_*()`, and ACPI tunnel/retimer power helpers.

## Integration Points
This file is a central integration layer between high-level Thunderbolt/USB4 policy and hardware config space. It is called by switch discovery and configuration code, tunnel setup code, retimer management, USB4 port sysfs-device code in `usb4_port.c`, XDomain support via `usb4_port_configure_xdomain()`, USB3/DP bandwidth managers, and NVM update paths. The `tb_cm_ops` hooks allow firmware or an alternate connection manager to proxy router operations and authentication-status reads.

## Risks
The code programs hardware state through many register masks, so incorrect bit definitions or offset calculations can silently misconfigure routers, adapters, or retimers. Native router operations depend on strict sequencing and timeout behavior; wrong fallback from CM proxy to native operation may duplicate or lose device state. Sideband and retimer NVM paths have fixed maximum data dwords, response-code mapping, and authentication state-loss behavior after retimer reset, all of which can cause partial updates or ambiguous errors. Bandwidth code must preserve consumed USB3 bandwidth and coordinate DP request/ack semantics or it can starve active streams or leave requests stuck. Several functions return best-effort false or generic `-EIO` on read failures, so callers need conservative fallback handling.

## Test/Build Signals
Build coverage comes from compiling the Thunderbolt driver with USB4 support and headers that define the register fields used here. Runtime signals include successful router enumeration, `usb4_port*` device creation, link-type reporting, wake event behavior, retimer scan/NVM update success, DP resource allocation, USB3 bandwidth allocation, and PCIe tunneling with extended encapsulation. Useful negative tests include unsupported router opcodes returning `-EOPNOTSUPP`, sideband no-response mapping to `-ENODEV`, NVM authentication status read before any other router operation, and timeout handling in link-width transitions and DP CM acknowledge waits.
