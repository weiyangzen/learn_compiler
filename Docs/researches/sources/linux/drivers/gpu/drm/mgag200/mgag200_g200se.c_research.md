# Research: sources/linux/drivers/gpu/drm/mgag200/mgag200_g200se.c

## Purpose
`mgag200_g200se.c` supports G200SE A and B server variants. It programs SE PCI/DAC defaults, reads the unique revision ID, selects revision-specific device limits and PLL implementations, computes high-priority memory levels, builds a BMC-capable pipeline, and exposes the shared constructor for both SE PCI IDs.

## Important APIs/Data Structures
- Public constructor: `mgag200_g200se_device_create()`.
- Private revision state lives in `struct mgag200_g200se_device.unique_rev_id`.
- PLL implementations: `mgag200_g200se_00_*` for older revisions and `mgag200_g200se_04_*` for revision 4+.
- Device info tables cover SE A/B revision buckets with max mode sizes, bandwidth caps, I2C bits 0/1, and the `bug_no_startadd` quirk for early SE A revisions.
- `mgag200_g200se_set_hiprilvl()` computes or selects memory priority settings by revision and mode bandwidth.

## Control Flow
The constructor allocates the SE container, initializes PCI options while preserving SGRAM, maps resources, reads `unique_rev_id` from register `0x1e24`, chooses device info based on SE A/B type and revision, chooses PLL funcs based on revision >= 4, initializes common device state and registers, probes VRAM, initializes mode config, creates primary plane/CRTC/BMC VGA output, resets config, and starts polling.

Atomic enable uses common format/timing and PLL update, then programs SE high-priority level before gamma and display enable. Older PLL check searches 25 MHz reference dividers with 160 to 320 MHz VCO and enforces 0.5 percent delta. Revision 4+ doubles the requested clock, searches wider VCO/divider space, derives `s` from VCO, and toggles DAC register `0x1a` after programming.

## Dependencies
The file depends on PCI, delay helpers, DRM atomic/KMS helpers, common mgag200 mode/output helpers, and register definitions. It consumes `enum mga_type` to distinguish SE A from SE B.

## Integration Points
`mgag200_drv.c` dispatches G200_SE_A and G200_SE_B to this constructor. Shared CRTC code consumes `bug_no_startadd`, bandwidth caps, and variant PLL callbacks. BMC VGA output supplies fallback connector behavior.

## Risks
- Revision ID zero aborts probe; hardware with unexpected ID behavior will not bind.
- Early SE A `bug_no_startadd` forces scanout offset assumptions and warns if nonzero start address is attempted.
- PLL revision split must match hardware revision semantics.
- High-priority level calculation is revision and mode dependent; mistakes can cause underruns or performance issues.

## Test/Build Signals
Build signals include both SE PCI IDs resolving to the constructor. Runtime signals include correct unique revision logging, mode limits per revision, successful PLL checks within tolerance, EDID on bits 0/1, and stable scanout on early start-address-quirk devices.
