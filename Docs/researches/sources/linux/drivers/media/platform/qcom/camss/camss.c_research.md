# Research: sources/linux/drivers/media/platform/qcom/camss/camss.c

## Purpose

This is the top-level Qualcomm CAMSS platform driver. It defines static resources for many Qualcomm SoCs, allocates and initializes CSIPHY/CSID/ISPIF/VFE subdevices, builds the media graph, handles async sensor binding, manages top-level power domains and interconnect bandwidth, and registers the platform driver.

## Important APIs/Data Structures

- Large `camss_subdev_resources` arrays describe clocks, rates, registers, interrupts, regulators, VFE ops, format tables, line counts, power domains, VBIF resources, and wrapper resources per SoC block.
- `struct camss_resources` instances such as `msm8916_resources`, `sdm845_resources`, `sm8250_resources`, `qcs8300_resources`, `sa8775p_resources`, and `x1e80100_resources` bind a SoC version to its resource arrays and counts.
- `camss_dt_match` maps device-tree compatibles to those resource sets.
- Platform lifecycle functions: `camss_probe()`, `camss_remove()`, and `camss_delete()`.
- Graph/lifecycle helpers: `camss_init_subdevices()`, `camss_register_entities()`, `camss_link_entities()`, `camss_parse_ports()`, and async notifier callbacks.
- Shared helpers: `camss_add_clock_margin()`, `camss_enable_clocks()`, `camss_disable_clocks()`, `camss_find_sensor_pad()`, `camss_get_link_freq()`, `camss_get_pixel_clock()`, `camss_pm_domain_on/off()`, `camss_buf_done()`, and `camss_reg_update()`.

## Control Flow

Probe allocates `struct camss`, selects resources from the OF match table, allocates subdevice arrays, conditionally allocates ISPIF for older versions, gets interconnect paths, configures top-level power domains, initializes subdevices, sets a 32-bit coherent DMA mask, initializes media and V4L2 devices, enables runtime PM, parses external sensor endpoints into async notifier entries, registers internal entities, creates internal media links, registers the media device, and finally registers the async notifier.

Resource initialization creates CSIPHY devices first, then VFE devices before CSID on platforms that need parent VFE access, optionally maps a CSID wrapper resource, then initializes CSID and ISPIF. Entity registration registers CSIPHY, CSID, ISPIF, and VFE entities with ordered unwinding on failure. Media links connect CSIPHY to every CSID, then either CSID to ISPIF to VFE for ISPIF-era SoCs or CSID source pads directly to VFE sink pads for newer SoCs.

Async endpoint parsing accepts only CSI-2 D-PHY endpoints, stores CSIPHY ID and lane polarity/position data, and binds remote sensors to CSIPHY host-private state. Notifier completion creates immutable enabled links from external sensor source pads to CSIPHY sink pads and registers subdevice nodes.

Runtime PM suspend/resume sets interconnect bandwidth to zero or to the SoC resource table values. Remove unregisters the notifier, internal entities, media/V4L2 state if no video references remain, and power-domain links.

## Dependencies

This file integrates Linux platform driver, OF graph, PM runtime/domain, interconnect, clock, DMA mask, media-controller, V4L2 async, and module APIs. It depends heavily on sibling CAMSS modules for CSIPHY, CSID, ISPIF, VFE, and format metadata. VFE generation ops referenced in resource tables come from files such as `camss-vfe-gen1.c`, `camss-vfe-gen3.c`, and other generation files outside this subset.

## Integration Points

The file is the root integration point for the CAMSS driver. Device-tree compatibles select the resource table; resource tables choose hardware ops and formats; `camss_init_subdevices()` delegates per-block setup; `camss_link_entities()` creates the internal media graph consumed by userspace and streaming code; `camss_buf_done()` and `camss_reg_update()` let CSID/top-level paths call into VFE output completion and update logic.

## Risks

The static resource tables are large and easy to desynchronize from device-tree names, clock-rate arrays, interrupt names, or hardware ops capabilities. Power-domain handling supports both named and legacy index-based attachment, so older DTBs and newer kernels need careful compatibility testing. Link creation is broad, linking many possible sources to sinks, and relies on userspace selecting valid routes. Probe error paths unwind multiple subsystems; missing cleanup can leave media entities, PM domains, or runtime PM state active. Endpoint parsing rejects non-D-PHY bus types even if hardware may support C-PHY in the future.

## Test/Build Signals

Build signals include successful compilation for all compatible resource sets and no missing symbols from sibling CAMSS modules. Runtime signals include successful probe for each listed compatible, complete media graph topology, async sensor links appearing after sensor probe, working runtime PM/interconnect bandwidth transitions, successful stream-on through the graph, and clean remove/unbind without refcount or genpd warnings.
