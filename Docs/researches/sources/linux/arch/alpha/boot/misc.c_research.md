# Research: sources/linux/arch/alpha/boot/misc.c

## Purpose
`misc.c` adapts the generic gzip inflate implementation for the Alpha compressed boot path. It provides the minimal input/output, CRC, memory-allocation, and fatal-error hooks expected by `inflate.c`, exposing a single `decompress_kernel()` routine used by `bootpz.c`.

## Important APIs/data structures
- Local gzip-style types: `uch`, `ush`, `ulg`.
- Global decompression state: `inbuf`, `window`, `insize`, `inptr`, `outcnt`, `input_data`, `input_data_size`, `output_data`, `output_ptr`, `bytes_out`, `free_mem_ptr`, `free_mem_end_ptr`.
- `fill_inbuf()`: exposes the embedded compressed kernel image as the inflate input stream.
- `flush_window()`: copies decompressed output from the inflate window to the final output buffer and updates CRC/byte counters.
- `error()`: prints through SRM and halts forever.
- `decompress_kernel(output_start, input_start, ksize, kzsize)`: top-level entry.
- `#include "../../../lib/inflate.c"`: statically imports the shared inflate engine.

## Control flow
`decompress_kernel()` initializes the input and output pointers, defines a temporary allocator window immediately above the output kernel image, allocates the 32 KiB inflate window with `malloc()`, initializes CRC tables via `makecrc()`, then calls `gunzip()`. The inflate engine pulls bytes through `fill_inbuf()`, writes produced blocks through `flush_window()`, and stops on `error()` if the compressed stream is malformed or truncated. The function returns `output_ptr`, the decompressed byte count/offset.

## Dependencies
- Shared kernel `inflate.c` implementation and its expected helper symbols.
- SRM output via `srm_printk` aliased as `puts`.
- Kernel utility headers for `memset`, `malloc`, and user-access types.

## Integration points
- Called only by `bootpz.c` as the compressed-image decompressor.
- Depends on the surrounding boot environment to provide `malloc()` semantics through the imported inflate support and manually seeded `free_mem_ptr` range.
- Uses SRM console output for fatal diagnostics during early boot.

## Risks
- Workspace sizing is hard-coded (`0x200000` allocator span and `HEAP_SIZE 0x3000` expectations), so larger inflate requirements could overflow silently.
- `fill_inbuf()` treats any second refill as fatal, which is correct only because the entire compressed image is preloaded contiguously.
- `error()` halts forever, so all faults are terminal.
- The imported inflate engine means behavior changes can arrive indirectly from shared library updates.

## Test/build signals
- Build-time inclusion of `inflate.c` means breakage often appears as compile/link failures if helper contracts change.
- Runtime validation is by successful decompression during compressed Alpha boot and by matching CRC/stream completion behavior.
