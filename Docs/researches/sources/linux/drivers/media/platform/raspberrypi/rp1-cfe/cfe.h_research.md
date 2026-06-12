# Research: sources/linux/drivers/media/platform/raspberrypi/rp1-cfe/cfe.h

## Purpose
This header declares shared RP1 CFE format types and lookup helpers used by the main CFE driver, CSI-2 subdevice, and PiSP FE subdevice.

## Important APIs/data structures
`enum cfe_remap_types` defines remap slots for 16-bit and compressed formats. `struct cfe_fmt` maps a V4L2 fourcc to a media-bus code, pixel depth, CSI-2 data type, remap fourccs, and capability flags. Flags identify metadata output, metadata capture, and FE-output formats. The header exports `cfe_default_format`, `find_format_by_code()`, `find_format_by_pix()`, `cfe_find_16bit_code()`, and `cfe_find_compressed_code()`.

## Control flow
There is no executable flow in this header. `cfe.c` defines the exported helpers and default format; `csi2.c` and `pisp-fe.c` call them during subdev format negotiation to constrain source-pad formats to the sink code or allowed remaps.

## Dependencies
The header includes media-bus format definitions, integer types, and V4L2 definitions. It is tied to the `formats[]` table in `cfe-fmts.h`, which supplies the data searched by the declared helpers.

## Integration points
This is the shared type contract that keeps CFE video-node formats, CSI2 stream formats, and FE output formats using the same mapping rules. The global `cfe_debug_verbose` declaration suggests a debug flag expected elsewhere, although this listed subset does not define it.

## Risks
Flag semantics are central to filtering formats for node types; changing them affects `cfe.c`, `csi2.c`, and `pisp-fe.c`. The remap helper declarations require `cfe.c` and the format table to remain consistent. An unresolved `cfe_debug_verbose` reference would be a link issue if used without a definition.

## Test/build signals
Successful compilation of the RP1 CFE module validates the shared declarations. Runtime format negotiation across CSI2 source pads and FE output pads is the main behavioral signal that the header/table contract is coherent.
