# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpaa2-ptp.c

## Purpose

`dpaa2-ptp.c` implements the DPAA2 PTP hardware clock driver for FSL MC `dprtc` objects. It binds the DPRTC object to the shared QorIQ PTP clock implementation, wires MC interrupts for PPS and external timestamp events, registers PTP clock capabilities, and publishes the active PHC index and `ptp_qoriq` pointer for DPAA2 Ethernet timestamping.

## Important APIs and Data Structures

- `dpaa2_ptp_probe()` and `dpaa2_ptp_remove()` are the FSL MC driver lifecycle callbacks for `dprtc` objects.
- `dpaa2_ptp_caps` is the `struct ptp_clock_info` capability table. It supports fine/time adjustment, get/set time, PPS, two external timestamp inputs, three periodic outputs, and uses `dpaa2_ptp_enable()` for event mask control.
- `dpaa2_ptp_enable()` maps PTP clock requests to DPRTC IRQ mask bits: `DPRTC_EVENT_ETS1`, `DPRTC_EVENT_ETS2`, and `DPRTC_EVENT_PPS`.
- `dpaa2_ptp_irq_handler_thread()` reads DPRTC IRQ status, reports PPS events through `ptp_clock_event()`, cleans up external timestamp events through `extts_clean_up()`, and clears the IRQ status.
- Shared globals `dpaa2_phc_index` and `dpaa2_ptp` are updated on successful probe and reset on remove.

## Control Flow

Probe allocates `struct ptp_qoriq`, allocates an MC portal, opens the DPRTC object, finds the `"fsl,dpaa2-ptp"` device-tree node, maps its register block, allocates MC IRQs, requests a threaded IRQ, enables DPRTC IRQs, initializes the QorIQ PTP clock with `ptp_qoriq_init()`, stores the PHC index and global pointer, and saves driver data.

Enable/disable requests do not directly toggle PTP clock registration; they update the DPRTC IRQ mask so PPS and external timestamp interrupts are delivered or suppressed. When enabling external timestamp input, stale event state is cleaned before mask update.

Remove clears `dpaa2_phc_index`, frees the QorIQ PTP clock resources, frees MC IRQs, closes DPRTC, and frees the MC portal.

## Dependencies

The file depends on Linux module, OF, OF address mapping, FSL MC, DPRTC command APIs, and the shared QorIQ PTP implementation from `<linux/fsl/ptp_qoriq.h>`. It includes `dpaa2-ptp.h` for the DPRTC declarations and shared globals.

## Integration Points

- `dpaa2-ethtool.c` reports timestamp capabilities and PHC index using `dpaa2_ptp` and `dpaa2_phc_index`.
- `dpaa2-eth.c` uses `dpaa2_ptp` to service RX/TX hardware timestamping and one-step timestamp setup.
- The FSL MC bus binds this driver to objects with type `"dprtc"`.
- The device tree must provide the `"fsl,dpaa2-ptp"` node and register resource used by `ptp_qoriq_init()`.

## Risks

- The global `dpaa2_ptp` pointer is shared with Ethernet code; ordering between Ethernet timestamp use and PTP remove must be safe at runtime.
- Probe requires both an MC DPRTC object and a matching OF node/register mapping; missing firmware description returns `-ENODEV` or mapping errors.
- IRQ status errors return `IRQ_NONE`, while event-mask programming errors propagate to PTP core callers.
- Remove clears the PHC index and frees PTP resources but relies on the QorIQ cleanup path for register unmapping details after successful init.

## Test and Build Signals

- Build validation requires DPRTC command support, FSL MC bus support, OF address support, and QorIQ PTP helpers.
- Runtime signals include successful `ptp_qoriq_init()`, a valid `/dev/ptp*` PHC index, `ethtool -T` showing hardware timestamp support on DPAA2 Ethernet, PPS event delivery, external timestamp event delivery, and clean unload/removal without stale globals.
