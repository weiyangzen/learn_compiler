# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_meta.h

## Purpose
This header defines Rogue META firmware processor register offsets, loader binary block formats, segmented MMU constants, bootloader defaults, stack/core-memory mappings, thread startup defaults, and META core compatibility IDs. It supports host-side firmware loading and control of META-based Rogue firmware.

## Important APIs/Data Structures
- Register address helpers: `META_CR_CTRLREG_BASE()`, thread control/status offsets, performance counter registers, core register access macros, clock control, cache/MMCU controls, and segmented MMU register macros.
- Loader formats: `struct rogue_meta_ldr_block_hdr`, `struct rogue_meta_ldr_l1_data_blk`, `struct rogue_meta_ldr_l2_data_blk`, and `struct rogue_meta_ldr_cfg_blk`.
- Loader command constants: `ROGUE_META_LDR_CMD_*` and `ROGUE_META_LDR_CFG_*`.
- Segment MMU constants: direct-map GPU segment IDs/ranges, data/text segment IDs, output address top-word macros for SLC/cache policy, segment alignment, and data-base cacheability encodings.
- Boot/default mappings: `ROGUE_FW_BOOTLDR_*`, `ROGUE_META_STACK_SIZE`, `ROGUE_META_COREMEM_*`, `ROGUE_FW_THR1_PC`, and `ROGUE_FW_THR1_SP`.
- Compatibility IDs: `META_CR_CORE_ID`, version field masks, known META core ID values, and `ROGUE_FW_PROCESSOR_META`.

## Control Flow
The header does not implement functions, but it describes the firmware loader/control sequence:
1. Use META register macros to access thread, PC/SP, privilege, performance, clock, and cache controls.
2. Parse META loader blocks and dispatch load-memory, load-core, load-MM-register, start-thread, zero-memory, and config commands.
3. Program segmented MMU base/limit/output registers for firmware data, text/bootloader, and direct-map windows.
4. Start or inspect firmware threads using predefined PC/SP and thread register access encodings.

## Dependencies
It includes `<linux/bits.h>` and `<linux/types.h>` for bit helpers and fixed-width types. It is otherwise self-contained and consists of register/format constants.

## Integration Points
This file integrates with firmware start/stop and META firmware loading code. It complements the processor-agnostic FWIF ABI by defining the processor-specific register map and bootloader memory layout for META firmware. The heap/base constants must remain compatible with firmware heap placement and device virtual addresses.

## Risks
- Register constants are manually maintained hardware values; transcription errors can break firmware boot or debug access.
- `META_CR_PERF_COUNT_THR_1` appears to shift by `META_CR_PERF_COUNT_THR_1` rather than `META_CR_PERF_COUNT_THR_SHIFT`, which would be risky if used.
- `META_CR_PERF_COUNT(ctrl, thr)` token-pastes names that already include shifted values; callers must verify the resulting encoding.
- Segmented MMU cacheability and output-address macros affect coherency between host, SLC, and META caches.
- Loader block structures lack local size assertions, so parser assumptions should be checked elsewhere.

## Test/Build Signals
- Kernel build catches syntax and macro-expansion errors for used paths.
- Firmware boot tests on META-based GPUs are the primary integration signal.
- Loader parser tests should cover all `ROGUE_META_LDR_CMD_*` and config commands.
- Register read/write smoke tests and cacheability/coherency tests are important for segmented MMU changes.
