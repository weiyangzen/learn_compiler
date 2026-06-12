# Research: sources/linux/drivers/hwtracing/intel_th/msu.h

## Purpose
`msu.h` defines Memory Storage Unit register offsets, control/status bits, multiblock descriptor layout, descriptor helpers, and wait-loop constants for `msu.c`.

## Important APIs/data structures
- Register offsets cover MSU global status/interrupt control and MSC0/MSC1 control, status, base, size, write pointer, and next-window address.
- Bit macros define MSU/MSC interrupts, enable/wrap/mode/burst fields, and pipeline-empty/wrap status.
- `struct msc_block_desc` is the packed hardware/software descriptor at the start of each multiblock page.
- Inline helpers compute data, total, and block sizes and detect wrap/last-written conditions.

## Control flow
This file has no executable flow. `msu.c` uses descriptor helpers during multiblock read iteration, window-size accounting, header clearing, and block wrap handling. Register constants are used during MSC configuration, interrupt acknowledgment, and stop/wait paths.

## Dependencies
It depends on page-size and bit macros available to kernel code. Its layout must match the MSC hardware descriptor ABI.

## Integration points
`msu.c` includes it directly. External buffer providers do not include this local header unless they need descriptor interpretation; `msu-sink.c` only uses the public buffer interface.

## Risks
Descriptor size and packing are critical because each trace page begins with `struct msc_block_desc`. Misinterpreting `valid_dw`, wrap tags, or block size can corrupt read ordering or expose invalid data. Register bit masks gate hardware enable/disable and interrupt handling.

## Test/build signals
Compilation of `msu.c` validates symbols. Runtime validation should include single and multiblock captures, wrapped-window reads, last-block detection, and timeout-free waits for `MSCSTS_PLE`.
