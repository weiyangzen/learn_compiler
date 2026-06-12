# Research: sources/linux/drivers/media/platform/allegro-dvt/nal-rbsp.h

## Purpose
This header declares a small RBSP bitstream engine used by the H.264 and HEVC NAL helpers. It abstracts reading and writing bit-level syntax elements so the same NAL traversal code can serve both parser and generator paths.

## Important APIs/Data Structures
The core structures are `struct rbsp`, which tracks data, size, bit position, consecutive zeros, selected operations, and error state, and `struct nal_rbsp_ops`, which provides callbacks for one bit, fixed-width bits, unsigned Exp-Golomb, and signed Exp-Golomb operations. Public symbols include global `write` and `read` ops plus `rbsp_init()`, `rbsp_unsupported()`, `rbsp_bit()`, `rbsp_bits()`, `rbsp_uev()`, `rbsp_sev()`, and `rbsp_trailing_bits()`.

## Control Flow
A caller initializes an `rbsp` with a buffer and either read or write ops. NAL syntax functions call the generic wrappers, which short-circuit once `rbsp->error` is set. `rbsp_trailing_bits()` appends or consumes the required stop bit and byte alignment bits.

## Dependencies
The header depends on kernel integer types and size definitions. Its implementation in `nal-rbsp.c` depends on log2 helpers and is used by `nal-h264.c` and `nal-hevc.c`.

## Integration Points
Allegro core indirectly uses this header through H.264 and HEVC SPS/PPS/VPS/filler generation. Any decoder-side user could also call the read paths declared here to parse NAL data into C structures.

## Risks
The global symbol names `read` and `write` are short and potentially collision-prone, though their linkage is through the driver object set. Consumers must check final return values because wrapper functions only record errors in the `rbsp` object.

## Test/Build Signals
Build signals are successful linking of `nal-rbsp.o` into `allegro.o`. Functional signals include round-trip parsing/generation of parameter-set RBSPs and correct failure returns when buffers are too small or unsupported syntax is encountered.
