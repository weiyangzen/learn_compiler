# Research: sources/linux/include/media/rcar-fcp.h

## Purpose
Declares the Renesas R-Car Frame Compression Processor handle API with stubs when the driver is disabled.

## Important APIs/Data Structures
- rcar_fcp_get()/put() acquire and release an FCP by device node.
- rcar_fcp_get_device() returns the backing struct device.
- rcar_fcp_enable()/disable() control runtime use.
- rcar_fcp_soft_reset() requests reset.
- Disabled CONFIG_VIDEO_RENESAS_FCP builds return ERR_PTR(-ENOENT), NULL, or success/no-op stubs.

## Control Flow
Display/video drivers acquire the FCP from firmware node, enable it around processing, optionally soft-reset it, and put it on teardown.

## Dependencies
- Forward declarations for struct device_node and rcar_fcp_device.
- CONFIG_VIDEO_RENESAS_FCP gate.

## Integration Points
- Used by Renesas video pipelines that share an FCP hardware block.

## Risks
- Callers must handle ERR_PTR from rcar_fcp_get().
- Enable/disable balance matters for shared hardware.
- Disabled stubs can make code paths appear successful without actual hardware control.

## Test/Build Signals
Build with FCP enabled/disabled. Runtime tests should cover get failure, enable/disable balance, soft reset, and device linkage.
