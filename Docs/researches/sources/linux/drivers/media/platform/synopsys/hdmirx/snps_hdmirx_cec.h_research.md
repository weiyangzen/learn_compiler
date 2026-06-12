# Research: sources/linux/drivers/media/platform/synopsys/hdmirx/snps_hdmirx_cec.h

## Purpose
This header defines the interface between the main Synopsys HDMI RX driver and its CEC support implementation.

## Important APIs/Data Structures
`struct hdmirx_cec_ops` provides callback hooks for register write, register read, and optional CEC enable/disable operations on the parent HDMI RX device. `struct hdmirx_cec_data` is the registration input containing the parent HDMI RX pointer, callbacks, device, and IRQ.

`struct hdmirx_cec` is the CEC runtime state shared internally by the CEC implementation: parent pointer, device, callbacks, logical-address bitmap, CEC adapter, RX message, TX status flags, completion booleans, and IRQ.

The exported functions are `snps_hdmirx_cec_register()` and `snps_hdmirx_cec_unregister()`.

## Control Flow
The header has no executable logic. The main driver fills `hdmirx_cec_data`, calls the register function, stores the returned handle, and later passes it to unregister.

## Dependencies
The header forward-declares `struct snps_hdmirx_dev` and references CEC framework types such as `struct cec_adapter` and `struct cec_msg` through included compilation units. It depends on the main and CEC source files including appropriate media and device headers.

## Integration Points
This is the boundary that prevents the CEC file from directly owning HDMI RX MMIO details. The main driver supplies accessors that lock and access registers, while CEC owns adapter semantics and IRQ interpretation.

## Risks
Because `struct hdmirx_cec` is exposed in the header rather than private to the C file, future users could accidentally couple to internal state. The optional enable/disable callbacks are nullable, so the CEC implementation must preserve checks before calling them.

## Test/Build Signals
Compilation of the composite HDMI RX object validates prototypes and struct visibility. Runtime signal is successful CEC adapter registration through `snps_hdmirx_cec_register()` and clean unregister during HDMI RX removal.
