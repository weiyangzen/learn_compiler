# Research: sources/linux/drivers/crypto/ccree/cc_sram_mgr.c

## Purpose
This file manages the driver’s software-reserved window within CryptoCell SRAM. It decides where allocations begin, hands out aligned offsets linearly, and emits descriptor sequences that copy constant words into SRAM.

## Important APIs/Data Structures
- `cc_sram_mgr_init`: initializes `drvdata->sram_free_offset`, optionally starting after a ROM-reserved prefix read from `HOST_SEP_SRAM_THRESHOLD` on older hardware.
- `cc_sram_alloc`: simple bump allocator returning an SRAM byte offset or `NULL_SRAM_ADDR`.
- `cc_set_sram_desc`: appends a BYPASS descriptor sequence that writes a caller-supplied array of 32-bit constants into successive SRAM locations.

## Control Flow
- Driver bring-up calls `cc_sram_mgr_init` once to choose the first free SRAM offset.
- Subsystems such as `cc_hash.c` request contiguous SRAM space through `cc_sram_alloc`.
- Once offsets are reserved, initialization code calls `cc_set_sram_desc` and submits the resulting descriptor sequence with `send_request_init` to materialize the constants in hardware SRAM.

## Dependencies
- `cc_driver.h` for `cc_drvdata`, hardware revision data, register access, and `drvdata_to_dev`.
- `cc_sram_mgr.h` for public declarations.
- `cc_host_regs.h` indirectly for the SRAM threshold register constant.
- Descriptor builder helpers from `cc_hw_queue_defs.h` via included headers.

## Integration Points
- `cc_hash.c` is the direct consumer in this subset: it allocates a single SRAM region for digest-length and larval digest constants and populates it during init and resume.
- Any other ccree engine needing persistent on-chip constants would share the same bump allocator, so allocation order across subsystems matters.

## Risks
- Allocation is linear with no free path. It assumes a fixed init-time reservation pattern and enough total SRAM for all subsystems.
- Alignment is enforced only to 4 bytes. If a future consumer needs stricter alignment, the allocator API must change.
- On pre-712 hardware, the SRAM pool start depends on a hardware register. If the threshold value is wrong or misread, software may overlap ROM-reserved memory.

## Test/Build Signals
- Build signal is straightforward.
- Runtime signal includes successful hash SRAM initialization and correct failures when requesting misaligned or oversized allocations.
- Mixed-subsystem init tests are useful because the allocator has no fragmentation handling or rollback.
