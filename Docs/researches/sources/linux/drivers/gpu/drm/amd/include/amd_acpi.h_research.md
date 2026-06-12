# Research: sources/linux/drivers/gpu/drm/amd/include/amd_acpi.h

## Purpose

This header defines AMD GPU ACPI method constants and packed argument/result structures for ATIF, ATPX, ATRM, and ATCS firmware interfaces. It is the driver-side ABI description used when AMDGPU exchanges display, power, PCIe, UMA, and platform notifications with system BIOS through ACPI control methods.

## Important APIs/Data Structures

- Packed ATIF structures include `atif_verify_interface`, `atif_system_params`, `atif_sbios_requests`, `atif_qbtc_arguments`, `atif_qbtc_data_point`, and `atif_qbtc_output`.
- Packed ATCS structures include `atcs_verify_interface`, `atcs_pref_req_input`, `atcs_pref_req_output`, `atcs_pwr_shift_input`, `atcs_get_uma_size_output`, and `atcs_set_uma_allocation_size_input`.
- `ATIF_QBTC_MAX_DATA_POINTS` is fixed at `99`, with static assertions tying ATIF brightness curve data to `MAX_LUMINANCE_DATA_POINTS` and `struct amdgpu_dm_luminance_data`.
- Function IDs and support bits cover ATIF verification, system parameters, BIOS requests, brightness transfer characteristics, undock notification, external GPU information; ATPX verification, power/mux/display mapping functions; and ATCS external state, PCIe performance, bus width, power shift, and UMA sizing.
- Numerous bit masks define notification support, pending BIOS requests, target GPU IDs, power source IDs, connector flags, HPD/DDC IDs, PCIe performance request levels, and return values.

## Control Flow

- There is no implementation flow in this header; it documents the buffer layouts and function selectors used by ACPI callers.
- A typical ATIF flow verifies the interface, reads system parameters to determine notification style, responds to ACPI Notify events by querying system BIOS requests, then dispatches display, thermal, power-source, brightness, or package-power work based on pending bits.
- ATPX flow verifies PowerXpress support, reads platform parameters, and then uses power and mux methods to coordinate integrated/discrete GPU switching.
- ATCS flow verifies chipset support, then handles external dock state, PCIe performance/bus-width requests, power-shift notifications, and UMA size queries/updates.

## Dependencies

- Includes `<linux/types.h>` for fixed-width integer aliases.
- References display-manager luminance definitions through static assertions, so users must include or otherwise expose `MAX_LUMINANCE_DATA_POINTS` and `struct amdgpu_dm_luminance_data` before these assertions are compiled in relevant contexts.
- Depends on Linux packed-structure attributes and compile-time `static_assert`.
- The actual ACPI evaluation logic lives elsewhere; this file only defines the ABI constants and payloads.

## Integration Points

- AMDGPU ACPI support code uses these constants when invoking ACPI methods named `ATIF`, `ATPX`, `ATRM`, and `ATCS`.
- Display code integrates through ATIF notifications for display switch, dGPU display events, panel brightness changes, and custom brightness transfer curves.
- Runtime power-management and hybrid graphics paths integrate through ATPX dGPU power and mux control.
- PCIe and platform-management paths integrate through ATCS performance requests, bus width control, power-shift control, and UMA sizing.

## Risks

- The structures are firmware ABI objects; changing field order, size, packing, or constants can break BIOS communication.
- Some comments describe alternate output sizes for the same function, so callers must validate returned buffer lengths before casting.
- Static assertions can create include-order sensitivity if luminance types are not visible.
- Firmware implementations may advertise support bits inconsistently, so runtime callers need defensive validation beyond these declarations.

## Test/Build Signals

- Build signal: packed structures and static assertions compile in ACPI/display integration units.
- Firmware probe signal: `VERIFY_INTERFACE` methods should return expected size/version/function bit data before callers use optional methods.
- Runtime signal: ACPI notification handling should convert pending ATIF bits into visible display, brightness, power, or thermal updates without malformed-buffer warnings.
- Failure signal: ACPI method failures, unexpected sizes, or unsupported bits should disable the affected feature path rather than corrupting driver state.
