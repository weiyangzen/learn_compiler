# Research: sources/linux/drivers/misc/sgi-gru/gru_instructions.h

## Purpose
Defines GRU user/kernel instruction formats, opcodes, status helpers, and inline command builders for issuing GRU control-block operations.

## Important APIs/Data Structures
Key structures are `struct gru_instruction_bits`, `struct gru_instruction`, `struct control_block_extended_exc_detail`, `union gru_mesqhead`, and `struct gru_control_block_status`. Inline APIs include `gru_vload()`, `gru_vstore()`, `gru_bcopy()`, `gru_gamir*()`, `gru_mesq()`, `gru_get_cb_status()`, `gru_check_status()`, `gru_wait()`, and pointer helpers for GSEG control blocks/data.

## Control Flow
Command helpers fill instruction fields, build the low command word with `__opdword()`, perform an ordered store, issue a memory barrier, and flush the cache line so hardware observes the command. Status helpers either read cached status directly or call external processing functions for non-active states and waits.

## Dependencies
Depends on x86_64 cache flush support, GRU constants, and external functions `gru_check_status_proc()`, `gru_wait_proc()`, `gru_wait_abort_proc()`, and `gru_get_cb_exception_detail()`.

## Integration Points
Used by fault handling, kernel MCS handles, userspace libraries mapping GSEGs, and exception-detail paths. It defines the instruction ABI consumed by GRU hardware.

## Risks
Bitfield layout and command-word masks must match hardware exactly. The inline helpers rely on cache-flush and ordering behavior; missing barriers can cause hardware to observe partially initialized commands.

## Test/Build Signals
Build on x86_64 validates architecture dependencies. Runtime tests should exercise instruction submission, status transitions, exception reporting, and user polling through GRU control blocks.
