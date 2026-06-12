# Research: sources/linux/drivers/usb/musb/musb_virthub.c

## Purpose
`musb_virthub.c` implements the single-port virtual root hub exposed by the MUSB host controller to usbcore. It translates root hub control/status requests into MUSB POWER/DEVCTL/test-mode operations, VBUS control, suspend/resume/reset sequencing, and `port1_status` change bits.

## Important APIs/data structures
- Exports `musb_host_finish_resume()`, `musb_port_suspend()`, `musb_port_reset()`, `musb_root_disconnect()`, `musb_hub_status_data()`, and `musb_hub_control()`.
- Uses `musb->port1_status` as the root-port status/change bitmap visible to usbcore.
- Uses delayed work fields such as `finish_resume_work` and `deassert_reset_work` owned by core state.
- Uses `MUSB_POWER_*`, `MUSB_TEST_*`, and `MUSB_PORT_STAT_RESUME` style status bits.

## Control flow
`musb_hub_status_data()` returns a one-byte bitmap when any high 16-bit change bits are set in `port1_status`. `musb_hub_control()` services usbcore hub requests. It validates port one, handles feature clear/set, returns hub descriptor/status, reports port status with the resume bit masked, starts MUSB on port power requests when appropriate, initiates reset/suspend, and enters USB test modes.

`musb_port_suspend()` asserts or clears root-port suspend. On suspend it sets `MUSB_POWER_SUSPENDM`, updates port status, moves OTG state to A_SUSPEND or B_WAIT_ACON, and may arm the OTG timer for HNP. On resume it clears suspend, sets `MUSB_POWER_RESUME`, marks resume status, and schedules `finish_resume_work`.

`musb_host_finish_resume()` clears `MUSB_POWER_RESUME`, marks suspend change, resumes root-hub polling, and returns state to A_HOST. `musb_port_reset()` asserts reset for 50 ms or deasserts it, invokes platform pre/post reset hooks, records high-speed mode, sets enable/change bits, and resets VBUS error retry. It also handles resume-before-reset timing constraints.

`musb_root_disconnect()` resets port status to powered plus connection-change, polls root hub status, clears active state, and updates OTG state for A_HOST/A_SUSPEND/A_WAIT_VFALL/HNP cases.

## Dependencies
This file depends on MUSB core state, register accessors, USB hub request definitions, unaligned helpers, delayed work/timer infrastructure, platform VBUS/reset hooks, and OTG state helpers.

## Integration points
`musb_host.c` registers `musb_hub_status_data()` and `musb_hub_control()` in the `hc_driver`. Platform and core interrupt paths call `musb_root_disconnect()` and the port reset/suspend helpers. `musb_host_poke_root_hub()` and usbcore polling consume the status changes emitted here.

## Risks
- Root reset/resume timing is USB-compliance sensitive; comments note specific OPT test failures if RESUME is not held long enough.
- `port1_status` high change bits are the only signal to usbcore; missing a change can stall enumeration or disconnect handling.
- VBUS/session side effects are important in OTG mode; powering the port can start MUSB host mode.
- Some states are approximate or platform-sensitive, such as DaVinci high-speed resume disconnect behavior.

## Test/build signals
Build coverage comes from host or dual-role configs. Runtime signals include hub descriptor reads, port power/reset/suspend/resume requests from usbcore, enumeration after reset, disconnect change reporting, HNP suspend behavior, and USB test mode requests through root hub control.
