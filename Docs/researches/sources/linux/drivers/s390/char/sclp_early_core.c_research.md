# Research: sources/linux/drivers/s390/char/sclp_early_core.c

## Purpose
Implements the low-level early SCLP command path, early console printing, read-SCP-info caching, memory-size discovery, machine feature detection, and early storage-info reading.

## Important APIs/Data Structures
Maintains preserved `sclp_early_sccb`, bootdata `sclp_info_sccb`, `sclp_init_state`, and `sclp_mask_compat_mode`. Public helpers include `sclp_early_cmd()`, `sclp_early_set_event_mask()`, early console checks, `sclp_early_printk()`, `sclp_emergency_printk()`, `sclp_early_read_info()`, memory/HSA accessors, and `sclp_early_read_storage_info()`.

## Control Flow
`sclp_early_cmd()` disables local IRQs, issues `servc`, waits for service-signal external interrupt through a wait PSW, then restores IRQ state. Early printk temporarily enables line-mode/VT220 masks, emits formatted SCCBs, then disables masks. Read-info tries forced then normal SCP info commands and caches a good response. Storage info iterates storage IDs and records online physical ranges.

## Dependencies
Depends on lowcore PSW/ctlreg manipulation, early SCCB memory below 2GB, EBCDIC conversion, SCLP structures, facility tests, physmem info, and machine feature APIs.

## Integration Points
Feeds `sclp_early.c`, memory initialization, early printk, emergency printing, and later SCLP mask compatibility behavior.

## Risks
Runs before normal interrupt/timer infrastructure, so PSW and control-register handling must be exact. The global early SCCB is reused for multiple command formats and must be correctly sized/aligned.

## Test/Build Signals
Runtime signals include early console output, successful Read SCP Info response `0x10`, correct memory size/HSA values, machine feature flags, and storage ranges.
