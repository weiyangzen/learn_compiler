# Research: sources/linux/drivers/usb/dwc3/glue.h

## Purpose
This header defines the DWC3 glue-layer interface to the core driver. It gives platform glue drivers a structured way to pass resources and policy into `dwc3_core_probe()`, delegate PM operations to the core, and, for special platforms, manually sequence core/host/gadget initialization when `skip_core_init_mode` is used.

## Important APIs/Data Structures
- `struct dwc3_properties` holds core properties such as `gsbuscfg0_reqinfo` and `needs_full_reinit`.
- `DWC3_DEFAULT_PROPERTIES` supplies default property values.
- `struct dwc3_probe_data` packages the core `struct dwc3`, MMIO resource, clock/reset handling policy, mode-init skipping policy, and software properties.
- Core lifecycle APIs: `dwc3_core_probe()`, `dwc3_core_remove()`, `dwc3_core_init()`, and `dwc3_core_exit()`.
- PM delegation APIs: `dwc3_runtime_suspend()`, `dwc3_runtime_resume()`, `dwc3_runtime_idle()`, `dwc3_pm_suspend()`, `dwc3_pm_resume()`, `dwc3_pm_prepare()`, and `dwc3_pm_complete()`.
- Role/mode APIs: `dwc3_host_init()`, `dwc3_host_exit()`, `dwc3_gadget_init()`, `dwc3_gadget_exit()`, `dwc3_enable_susphy()`, and `dwc3_set_prtcap()`.

## Control Flow
Typical glue drivers fill `struct dwc3_probe_data` and call `dwc3_core_probe()`, letting the core handle hardware setup and mode initialization. PM callbacks in glue drivers perform platform-specific work, then call the matching DWC3 PM helper. Platforms using `skip_core_init_mode` call `dwc3_core_init()`, set PRTCAP as needed, and explicitly enter host or gadget mode with `dwc3_host_init()` or `dwc3_gadget_init()`, then unwind in reverse.

## Dependencies
This header includes Linux types and DWC3 `core.h`. It depends on DWC3 core structures, register mode constants, and platform resource semantics but does not itself implement behavior.

## Integration Points
- Public contract between SoC/platform glue drivers and the generic DWC3 core.
- Connects role switching and special sequencing to the host implementation in `host.c` and gadget implementation in `gadget.c`.
- Exposes PM hooks so platform drivers can keep DWC3 core power management centralized.

## Risks
- The `skip_core_init_mode` APIs are explicitly constrained; calling host/gadget init before core init or without setting the correct PRTCAP can leave hardware in the wrong role.
- Glue drivers that ignore clocks/resets must ensure equivalent platform setup elsewhere.
- Mismatched init/exit ordering can leak xHCI platform devices, USB gadgets, or leave SUSPHY/PRTCAP in a stale state.

## Test/Build Signals
- Build coverage comes from DWC3 glue drivers including this header and resolving exported core symbols.
- Runtime signals include successful platform probe/remove, role switching, runtime/system suspend and resume, and correct host/gadget mode bring-up on platforms using normal or skipped core initialization.
