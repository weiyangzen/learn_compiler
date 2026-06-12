# Research: sources/linux/drivers/gpu/drm/drm_panic_qr.rs

## Purpose

This Rust file implements the no-allocation QR encoder used by DRM panic QR-code mode. It turns panic text or compressed panic data plus an optional URL prefix into a low-error-correction QR bitmap stored in caller-provided buffers, suitable for use from the C panic handler after all memory has already been allocated.

## Important APIs/Data Structures

The exported C ABI functions are `drm_panic_qr_generate()` and `drm_panic_qr_max_data_size()`. `drm_panic_qr_generate()` writes a 1-bit-per-module QR image into the `data` buffer and returns the QR width, or `0` if input or buffers cannot produce a QR code. `drm_panic_qr_max_data_size()` estimates how many bytes of data fit into a requested QR version with or without a URL prefix.

Internal structures include `Version`, `VersionParameter`, `Segment`, `DecFifo`, `SegmentIterator`, `EncodedMsg`, `EncodedMsgIterator`, and `QrImage`. Static tables encode low-error-correction QR version parameters, generator polynomials, alignment-pattern coordinates, version information, format info for mask zero, GF(256) exponent/log tables, padding bytes, and numeric encoding sizes.

## Control Flow

`drm_panic_qr_generate()` validates minimum buffer sizes and `data_len <= data_size`, creates mutable slices from raw pointers, and chooses one or two QR segments. Without a URL, the input data is encoded as a binary segment. With a URL, the URL bytes are encoded as a binary segment and the panic data is encoded as a compact numeric segment.

`EncodedMsg::new()` picks the smallest QR version whose low-error-correction data capacity can fit all segments, clears the temporary buffer, writes segment headers, length fields, payload bits, a stop marker, padding bytes, and Reed-Solomon error correction bytes. `EncodedMsgIterator` then yields the bytes in QR interleaving order across data blocks and EC blocks.

Numeric data encoding uses `Segment::Numeric` and `DecFifo`: each seven input bytes are converted to up to seventeen decimal digits, then emitted as QR numeric groups of up to three digits. The custom `div10()` avoids unavailable 64-bit division helpers on arm32 by using a multiply-by-inverse implementation.

`QrImage::new()` clears the output image and draws finder, alignment, timing, version, format, and data areas. Data bits are placed in the QR zig-zag scan order while skipping reserved modules. The implementation uses low error correction and a fixed checkerboard mask; `draw_maskinfo()` writes the corresponding format bits.

`drm_panic_qr_max_data_size()` rejects versions outside 1 through 40. For URL mode, it subtracts the two segment headers/length fields and applies an approximate conversion overhead for binary-to-decimal numeric encoding. For raw mode, it subtracts a small binary segment overhead.

## Dependencies

The file depends on Rust-for-Linux `kernel::prelude::*`, `CStr`, core slices, and the `#[export]` ABI used by C callers. It intentionally does not allocate; all state is on the stack or in the C-provided buffers.

The C integration is in `drm_panic.c`, which preallocates buffers, optionally compresses kmsg data, builds the URL prefix, calls the exported functions, and then blits the 1-bit QR image to the scanout buffer.

## Integration Points

`drm_panic.c` calls `drm_panic_qr_max_data_size()` to decide how much compressed kmsg data can be encoded at a configured maximum QR version. It calls `drm_panic_qr_generate()` with either a NULL URL for raw binary QR content or a URL prefix for binary URL plus compact numeric panic data.

The output format is a linear monochrome bitmap where each row begins at a byte boundary. The returned width is used by the C side to compute pitch, canvas size, scaling, and margin.

## Risks

The exported functions are unsafe because they trust C-provided raw pointers and sizes. The explicit size checks require `data_size >= 4071`, `tmp_size >= 3706`, and `data_len <= data_size`, but pointer validity and URL NUL termination remain caller obligations.

The QR encoder is simplified. It only supports low error correction, fixed mask zero, and the first mask's format information. It does not search for the visually best QR mask, and `drm_panic_qr_max_data_size()` is an estimate in URL mode rather than a full capacity proof for every input shape.

Correctness depends on the static QR tables, interleaving logic, reserved-module detection, and numeric conversion. Off-by-one errors in drawing reserved areas or moving through QR modules could produce unreadable QR codes even if the function returns a width.

## Test/Build Signals

Build signals include successful Rust-for-Linux compilation and C linkage of the two exported symbols when DRM panic QR support is enabled. Arm32 builds should avoid unresolved 64-bit division helpers through the custom `div10()` path.

Runtime signals include `drm_panic_qr_generate()` returning nonzero widths for representative raw and URL inputs, returning zero for insufficient buffers or oversized data, QR images scanning correctly with standard readers, and `drm_panic_qr_max_data_size()` allowing `drm_panic.c` to fit compressed logs without buffer overrun.
