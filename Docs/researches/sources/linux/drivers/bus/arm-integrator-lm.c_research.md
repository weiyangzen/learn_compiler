# Research: sources/linux/drivers/bus/arm-integrator-lm.c
## Purpose
This file implements the ARM Integrator/AP Logical Module bus driver. It reads the Integrator system controller's module-presence bitmap and populates device-tree child nodes for whichever expansion slots are physically populated.

## Important APIs/Data Structures
There are no complex persistent structures; the main logic lives in `integrator_lm_populate()` and `integrator_ap_lm_probe()`. The key constants are `INTEGRATOR_SC_DEC_OFFSET`, `INTEGRATOR_AP_EXP_BASE`, and `INTEGRATOR_AP_EXP_STRIDE`, which define where the system controller reports module presence and how logical-module slot address windows are laid out.

## Control Flow
`integrator_ap_lm_probe()` locates the global system-controller node through the `"arm,integrator-ap-syscon"` match, converts it to a `regmap`, reads the decode register, and loops over the four possible module slots. For every populated slot it logs detection and calls `integrator_lm_populate()`.

`integrator_lm_populate()` walks the driver's own child DT nodes, resolves each child's first register resource, and compares its base address to the expected slot window. Matching nodes are populated via `of_platform_default_populate()`, which first brings up the slot syscon and then any subordinate devices.

## Dependencies
The file depends on DT helpers, `regmap`, `syscon`, platform-device population, and the Integrator/AP memory map contract encoded in the bindings. It assumes another node in the tree provides a globally discoverable syscon for the system controller.

## Integration Points
The driver binds to `"arm,integrator-ap-lm"` and depends on a separate `"arm,integrator-ap-syscon"` node. Its only real integration role is to instantiate the child platform devices that model whatever logical modules are fitted in each expansion slot.

## Risks
Population is driven entirely by comparing DT child resource bases to computed slot base addresses. If the device tree uses unexpected address layouts or omits the system controller, the driver cannot discover or instantiate modules. It also hardcodes four slots, matching Integrator/AP expectations but limiting reuse.

Because it uses `of_platform_default_populate()` directly, malformed child descriptions can fail the entire slot bring-up path rather than isolating one bad device.

## Test/Build Signals
Build signals are the simple OF match table and `module_platform_driver()` registration. Runtime signals include errors when the syscon cannot be found or read, plus `detected module in slot N` and `populate module @... from DT` messages when module discovery succeeds.
