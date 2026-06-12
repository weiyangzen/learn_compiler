# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/modes/interface/isp_types.h

## Purpose
Declares common ISP stream formats and frame base-address slots shared between host/SP/ISP code.

## Important APIs/Data Structures
`enum sh_stream_format` represents YUV420 legacy/current, YUV422, RGB, RAW, and binary streams. `struct s_isp_frames` stores XMEM base pointers for primary/secondary output, input YUV/RAW, VF output, overlay, qplane/GDC paths, and YUV16 inputs.

## Control Flow
No executable flow. The struct is a global-style address bundle populated by host or SP and consumed by binaries.

## Dependencies
Requires CSS frame/output structures only through forward declaration of `ia_css_3a_output`; pointer fields are plain `char *`.

## Integration Points
Used by ISP binaries and runtime code that map frame planes into XMEM-visible addresses.

## Risks
Frame plane pointer order must match firmware expectations. Format enum comments note RGB565 uses special bit-depth handling via a global variable.

## Test/Build Signals
Compile validates enum and struct visibility. Runtime frame-output tests should cover multi-plane YUV, raw, VF, and secondary outputs.
