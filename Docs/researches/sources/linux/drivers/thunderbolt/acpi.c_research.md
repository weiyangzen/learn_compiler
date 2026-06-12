# Research: sources/linux/drivers/thunderbolt/acpi.c

## Purpose
This file provides ACPI integration for Thunderbolt/USB4. It creates device links for tunneled PCIe ports, interprets platform native-control permissions, controls retimer power through ACPI DSMs, and binds Thunderbolt devices to ACPI companions.

## Important APIs/Data Structures
Public APIs include `tb_acpi_add_links()`, `tb_acpi_is_native()`, `tb_acpi_may_tunnel_usb3()`, `tb_acpi_may_tunnel_dp()`, `tb_acpi_may_tunnel_pcie()`, `tb_acpi_is_xdomain_allowed()`, `tb_acpi_power_on_retimers()`, `tb_acpi_power_off_retimers()`, `tb_acpi_init()`, and `tb_acpi_exit()`. Internal data includes the retimer DSM GUID and `struct acpi_bus_type tb_acpi_bus`.

## Control Flow
`tb_acpi_add_links()` walks ACPI devices looking for `usb4-host-interface` references to the NHI and creates runtime-PM device links from PCIe root/downstream ports to the NHI. Tunnel permission helpers consult ACPI `_OSC` native USB4 control bits only when native control is granted. Retimer power calls query current DSM state, then invokes the set-online DSM if a change is needed. ACPI bus callbacks find companions for switches and USB4 port devices by `_ADR` hierarchy and mark ports as offline-capable when required DSMs exist.

## Dependencies
It depends on ACPI, PCIe device helpers, runtime PM, Thunderbolt core types from `tb.h`, and platform `_OSC` globals.

## Integration Points
Thunderbolt domain initialization registers the ACPI bus type and may create device links for power ordering. USB4 retimer flows call the power helpers before normal retimer access.

## Risks
ACPI namespace assumptions are strict: host router/device router `_ADR == 0` and downstream port `_ADR == lane adapter`. DSM failures return `-EIO` or `-EBUSY`, so callers must distinguish platform failure from non-USB4/TBT cable mode.

## Test/Build Signals
Runtime signals include created device links, correct native-control gating of tunnels, ACPI companions on switches/ports, `usb4->can_offline` set when DSMs exist, and successful retimer power transitions.
