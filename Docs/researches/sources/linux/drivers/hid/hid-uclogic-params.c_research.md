# Research: sources/linux/drivers/hid/hid-uclogic-params.c

## Purpose
Discovers and constructs UC-Logic tablet interface parameters: descriptor replacements, pen/frame report IDs, report rewrite flags, event hooks, battery reports, and invalid-interface decisions for many UC-Logic/Huion/UGEE/XP-PEN variants.

## Important APIs/Data Structures
- `uclogic_params_init()`: top-level VID/PID and interface switch that fills `struct uclogic_params`.
- `uclogic_params_get_desc()`: concatenates common, pen, and frame descriptor fragments into one replacement report descriptor.
- `uclogic_params_cleanup()` and helper cleanup functions: free descriptor fragments and event hooks.
- `uclogic_params_pen_init_v1()` / `uclogic_params_pen_init_v2()`: retrieve USB string descriptors and generate v1/v2 pen descriptor templates.
- `uclogic_params_huion_init()`, `uclogic_params_ugee_v2_init()`, and `uclogic_params_init_ugee_xppen_pro()`: family-specific parameter probing flows.
- `uclogic_params_ugee_v2_init_event_hooks()`: creates reconnect raw-event hooks for battery-capable wireless tablets.

## Control Flow
The top-level initializer validates USB HID input, records USB interface count/number, and dispatches by combined VID/PID. Older devices either get fixed descriptors when the original descriptor size matches or are marked invalid on non-useful interfaces. Huion flows read firmware and pen parameter string descriptors, choose v1/v2 descriptors, and add frame/touch/dial subreports. UGEE v2 flows send magic probe data, read descriptor 100, parse tablet dimensions/button count/frame type, generate pen and frame descriptors, optionally add battery reporting and reconnect event hooks, and mark failed probe interfaces invalid. XP-PEN Pro variants reuse the UGEE probe but substitute custom frame/pen templates and special dial/coordinate handling.

## Dependencies
- `hid-uclogic-params.h` structures and quirk bits.
- `hid-uclogic-rdesc.h` fixed descriptors, templates, placeholder IDs, and UGEE probe data.
- USB control/string/interrupt messages and HID device/interface metadata.
- Kernel allocation, unaligned little-endian helpers, string helpers, workqueues, and list APIs.

## Integration Points
- Called by `hid-uclogic-core.c` before HID parse and on resume.
- Supplies descriptors consumed by core `report_fixup()` and report IDs/flags consumed by core raw-event rewriting.
- Uses `struct uclogic_drvdata.quirks` for battery and mouse-frame behavior.
- Includes `hid-uclogic-params-test.c` under `CONFIG_HID_KUNIT_TEST`.

## Risks
- Device behavior depends on USB string descriptors and magic packets discovered from vendor drivers; firmware differences can make probing fail or misclassify devices.
- Ownership is subtle because params contain multiple kmalloc-backed descriptor fragments and event hook lists copied by value.
- `uclogic_params_ugee_v2_init_event_hooks()` has allocation failure paths where a partially allocated list can require cleanup by the caller's error path.
- Descriptor-size matching avoids patching unknown descriptors but can silently preserve broken descriptors if firmware sizes change.

## Test/Build Signals
- KUnit coverage exists for UGEE v2 descriptor parsing and event hook cleanup.
- Build validates many descriptor symbols and HID/USB helper calls.
- Runtime debug output from `uclogic_params_hid_dbg()` and HID error logs are primary diagnostics for parameter probing.
