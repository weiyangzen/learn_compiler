# Research: sources/linux/drivers/media/platform/qcom/camss/camss-ispif.c

## Purpose
This file implements the ISPIF V4L2 bridge used by older Qualcomm CAMSS SoCs. It routes CSID streams to VFE PIX/RDI inputs, manages ISPIF reset and power, configures clock muxes, CID masks, packing, interrupts, and provides per-line format negotiation and media entity registration.

## Important APIs/Data Structures
Important static tables are `ispif_formats_8x16` and `ispif_formats_8x96`. Public functions are `msm_ispif_subdev_init()`, `msm_ispif_register_entities()`, and `msm_ispif_unregister_entities()`. Key runtime callbacks include `ispif_set_power()`, `ispif_set_stream()`, pad format ops, `ispif_link_setup()`, and SoC-specific ISRs `ispif_isr_8x16()` and `ispif_isr_8x96()`.

## Control Flow
Init chooses line count by CAMSS version, allocates one `struct ispif_line` per CSID, assigns supported format tables, maps ISPIF and clock-mux MMIO, requests an IRQ handler, acquires normal and reset clocks, and initializes locks/completions. Power-on is reference counted; the first user resumes runtime PM, enables clocks, and resets the relevant VFE-side ISPIF block. Stream-on validates a remote sink link, locks configuration, selects clock mux and CSID source, enables CID and IRQ masks, optionally configures plain packing for packed 10-bit modes, and issues an enable-frame-boundary command. Stream-off issues disable-frame-boundary, waits for idle status, then unwinds packing, IRQ, CID, CSID, and clock-mux state.

## Dependencies
The file depends on Linux MMIO polling, completions, clocks, mutexes, runtime PM, platform resources, and V4L2/media APIs. It uses CAMSS helpers for clocks and power domains, CSID helper `msm_csid_get_csid_id()`, and VFE line/device structures to derive downstream routing.

## Integration Points
Each ISPIF line appears as a media entity named `msm_ispifN` between CSID and VFE. Link setup captures upstream CSID and downstream VFE metadata, while streaming converts those cached ids into hardware mux, CID, and command-register programming. The main CAMSS driver calls the init/register/unregister functions only when `camss->ispif` exists.

## Risks
The file has several hardware-version branches; unsupported versions return `-EINVAL`. Power-domain reset enables both VFE power domains and must unwind correctly on failures. `ispif_set_intf_cmd()` maintains cached command words shared per VFE, so `config_lock` must protect concurrent line updates. Stop waits can time out if frame-boundary disable is not observed. The code currently assumes virtual channel 0 and derives CID as `vc * 4`.

## Test/Build Signals
Runtime signals include reset completion IRQ bits, no overflow messages from PIX/RDI status, successful stream-on/off without `ispif is busy` or stop timeout logs, and correct packed-mode behavior on 8x96/8x53/660. Build coverage should catch dependencies on VFE and CSID helper APIs.
