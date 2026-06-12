# Research: sources/linux/drivers/media/platform/qcom/camss/camss-csid.c

## Purpose

This file is the common Qualcomm CAMSS CSID subdevice implementation. It owns supported format tables, V4L2 subdev registration, pad format negotiation, power and clock sequencing, media link setup, test-pattern control plumbing, and resource initialization shared by version-specific CSID hardware ops.

## Important APIs/Data Structures

- `formats_4_1`, `formats_4_7`, and `formats_gen2` map media bus codes to CSI-2 data type, decode format, bits per pixel, and samples per pixel.
- Exported `csid_formats_4_1`, `csid_formats_4_7`, and `csid_formats_gen2` point resource data at the correct format table.
- `csid_find_code()`, `csid_get_fmt_entry()`, `csid_hw_version()`, `csid_src_pad_code()`, and `csid_is_lite()` are shared helper APIs.
- `csid_set_power()` handles parent VFE/IFE get/put, runtime PM, regulators, clock-rate selection, clock enable, IRQ enable, reset, and hardware-version read.
- `csid_set_stream()`, pad ops, media ops, and ctrl ops form the V4L2 subdev behavior.

## Control Flow

- `msm_csid_subdev_init()` stores CAMSS/resource pointers, runs the version-specific `subdev_init()`, maps registers, requests IRQ with `IRQF_NO_AUTOEN`, copies clock and regulator resources, and initializes reset completion.
- `msm_csid_register_entity()` initializes the subdev, optional test-pattern control, active formats, pads, media entity, and registers the subdev with the V4L2 device.
- Power-on gets the parent device, resumes runtime PM, enables regulators, calculates/sets CSID clock rates from upstream link frequency, enables clocks/IRQ, resets hardware, and reads the hardware version.
- Link setup enforces single remote links, blocks CSIPHY links while testgen is active, captures CSIPHY ID/lane count/lane assignment, and tracks enabled source-pad virtual channels.
- Pad format negotiation clamps size to 1..8191, validates sink codes against the selected format table, mirrors sink formats to source pads when testgen is disabled, and allows source-only format selection when testgen is active.
- Streaming validates link or testgen presence, syncs controls, and invokes the version-specific `configure_stream()` when VC state needs updating.

## Dependencies

- Depends on CAMSS core structures in `camss.h`, CSIPHY structures, V4L2/media APIs, runtime PM, regulators, clocks, platform resources, IRQs, and MIPI CSI-2 data type definitions.
- Calls version-specific operation tables declared in `camss-csid.h`.
- Parent device operations are mandatory for VFE/IFE coordination and, on some versions, register-base lookup.

## Integration Points

- CSID sits between CSIPHY/source pads and downstream ISP/VFE entities in the media graph.
- The enabled source-pad mask in `csid->phy.en_vc` is the common contract used by version-specific files to choose which RDI streams to program.
- Test-pattern controls integrate with media-link policy so internal generation and external CSIPHY input are mutually exclusive.
- Clock rates derive from upstream link frequency, tying format/lane negotiation to power-on behavior.

## Risks

- The listed source contains duplicate `struct csid_device *csid` and duplicate `devm_request_irq()` lines in places, which are direct build hazards.
- `csid_set_power()` has multiple error exits; missing parent-device put or runtime PM cleanup would leak power references.
- `csid_set_stream()` configures hardware only when `need_vc_update` is set, so link changes must always toggle that flag.
- Format mirroring across four source pads must stay aligned with RDI-to-pad mapping in hardware-specific code.

## Test/Build Signals

- Build should compile common CSID and all operation tables into `qcom-camss.o` with no duplicate declaration errors.
- Configuration tests should cover subdev registration, media links, test-pattern control creation, and format enumeration on sink/source pads.
- Runtime tests should cover power on/off, reset timeout, clock-rate calculation from link frequency, live CSIPHY links, testgen-only streaming, multi-VC source pads, and unregister cleanup.
