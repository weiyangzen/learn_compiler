# Research: sources/linux/drivers/usb/host/xhci-hub.c

## Purpose

This file implements xHCI roothub behavior for USB core hub requests, port status reporting, port power/link/reset/test-mode operations, BOS descriptor construction, and bus suspend/resume handling for USB2 and USB3 roothubs.

## Important APIs and data structures

- Exported hub APIs: `xhci_hub_control()`, `xhci_hub_status_data()`, `xhci_bus_suspend()`, `xhci_bus_resume()`, and `xhci_get_resuming_ports()`.
- Utility APIs: `xhci_port_state_to_neutral()`, `xhci_get_rhub()`, `xhci_ring_device()`, `xhci_set_link_state()`, `xhci_test_and_clear_bit()`, and `xhci_port_is_tunneled()`.
- Descriptor helpers build USB2/USB3 hub descriptors and USB3/USB3.1/USB3.2 BOS device capability descriptors from cached port capabilities and PSI data.
- Port helpers handle power, disable, change-bit clearing, remote wake masks, test mode entry/exit, resume signaling, and USB3 link-state reporting.
- State is centered on `struct xhci_hub`, `struct xhci_port`, and `struct xhci_bus_state` reachable from the HCD speed-specific roothub.

## Control flow

`xhci_hub_control()` is the main request dispatcher under `xhci->lock`. It handles descriptor reads, hub/port status reads, feature set/clear requests, port reset/warm reset, suspend/resume transitions, power toggles, U1/U2 timeout programming, USB2 test mode, USB3 compliance-mode requests, and change-bit clearing. It chooses the USB2 or USB3 roothub with `xhci_get_rhub()` and maps USB core's one-based port index to xHCI port structures.

Port status reporting reads PORTSC, translates xHCI link states into USB hub status bits, handles CAS/compliance/resume special cases, reports tunneled USB4 state when Intel shadow registers support it, and clears/resolves resume timers as needed. `xhci_hub_status_data()` builds the hub interrupt bitmap from live PORTSC change bits plus saved bus-state resume/suspend flags and stops polling when nothing is pending.

Bus suspend first validates that no relevant port is resuming or over-current, prepares neutral PORTSC writes for U3 and wake masks, stops devices before suspending links, writes port settings, and marks HCD suspended. Bus resume writes wake/link-state changes, handles a missing-CAS quirk with warm reset, performs USB2 resume delays, waits for PLC completion, clears PLC, and rings devices to restart endpoints.

## Dependencies

The file depends on USB core hub constants, xHCI register and command helpers, PCI helpers for Intel-specific tunnel detection, PM runtime, timers/completions, and tracepoints. It uses `xhci_find_next_ext_cap()` and Intel SPR shadow constants from the extended-capability definitions.

## Integration points

The Linux USB core calls these methods through the xHCI `hc_driver`. The functions coordinate with command-ring code for stopping endpoints, with event handling for port change completion state, with memory initialization that builds `xhci->usb2_rhub`, `xhci->usb3_rhub`, and `xhci->hw_ports`, and with controller quirks such as compliance recovery, broken PED, missing CAS, wake disable, and Intel tunnel reporting.

## Risks

PORTSC writes are delicate because read-only, write-one-to-clear, write-one-to-set, and reserved-zero bits must be normalized by `xhci_port_state_to_neutral()`. Hub-control paths frequently drop the xHCI lock around sleeps, command waits, or ACPI power calls, so state may change between reads and writes. Link-state transitions have hardware timing dependencies and quirk branches. Descriptor generation depends on correct PSI caching. This snapshot contains duplicated or malformed-looking comment/text fragments in a few areas, which should be treated as build-review signals.

## Test/build signals

Build signal comes from xHCI host driver compilation with PM enabled and disabled. Runtime signals include correct USB2/USB3 roothub descriptors, port connect/reset/suspend/resume behavior, hub interrupt bitmaps on port changes, successful bus suspend/resume under remote-wakeup configurations, compliance/test-mode behavior on supported ports, and no incorrect port-state changes when clearing change bits.
