# Research: sources/linux/drivers/scsi/csiostor/csio_defs.h

## Purpose

`csio_defs.h` provides common low-level definitions for the Chelsio FCoE driver. It includes shared constants, list helpers, fallback 64-bit MMIO accessors, statistics macros, WWN validation, and a small generic state-machine wrapper used by csiostor components.

## Important APIs and Data Structures

- Constants include `CSIO_INVALID_IDX`, `CSIO_DID_MASK`, and `CSIO_WORD_TO_BYTE`.
- Statistics macros `CSIO_INC_STATS()` and `CSIO_DEC_STATS()` increment/decrement a named `stats` field in an object.
- `CSIO_VALID_WWN()` performs a simple WWN first-nibble validation check.
- Fallback `readq()` and `writeq()` implement 64-bit register access with two 32-bit operations when the architecture does not define them.
- `csio_list_deleted()`, `csio_list_next()`, and `csio_list_prev()` are convenience helpers around `struct list_head`.
- `enum csio_ln_ev` defines local-node state-machine events such as link up, fabric init done, link down, logout, close, and max event.
- `struct csio_sm` stores a state-machine list node and a function pointer state.
- Inline state helpers are `csio_set_state()`, `csio_init_state()`, `csio_post_event()`, `csio_get_state()`, and `csio_match_state()`.
- `CSIO_ASSERT()` maps to `BUG_ON()`, while `CSIO_DB_ASSERT()` is active only with `__CSIO_DEBUG__`.

## Control Flow

State-machine users embed or point to a `struct csio_sm`, initialize its state function with `csio_init_state()`, transition with `csio_set_state()`, and dispatch events with `csio_post_event()`. `csio_post_event()` directly calls the current state function, passing the state-machine pointer and event value. `csio_match_state()` compares the current function pointer with a known state function.

The list helpers are used by timer and cleanup loops to walk or rewind generic list entries. The fallback MMIO helpers read/write low then high 32-bit halves for a 64-bit register.

## Dependencies

- Linux kernel headers provide list, timer, PCI, jiffies, BUG, and basic kernel types.
- The local-node state machine depends on a forward declaration of `struct csio_lnode`; actual state handlers are implemented in other csiostor files.
- The `readl()`/`writel()` primitives used by fallback `readq()`/`writeq()` come from architecture I/O headers included transitively by kernel headers.

## Integration Points

- `csio_hw.c` uses the same state-machine idiom for hardware states even though this header names local-node event types.
- `csio_attr.c` uses `CSIO_VALID_WWN()` for NPIV WWN validation.
- Cleanup paths in `csio_hw.c` use `csio_list_prev()` while deleting entries during iteration.
- Statistics macros are broadly used across csiostor modules for hardware, event, lnode, rnode, and management counters.

## Risks

- `csio_post_event()` casts a generic pointer to `struct csio_sm *` and invokes the stored function with that pointer; embedding layouts must keep the state-machine object compatible with handler expectations.
- `CSIO_VALID_WWN()` only checks the high nibble of the first byte; it is not a comprehensive WWN validator.
- The fallback `readq()`/`writeq()` ordering may not match all hardware expectations for atomic 64-bit register access.
- `CSIO_ASSERT()` is fatal and should not be used for recoverable input validation.

## Test and Build Signals

- Build signal is successful inclusion by all csiostor compilation units without duplicate `readq()`/`writeq()` definitions on architectures that provide them.
- State-machine validation should cover initialization, transition, event dispatch, and state matching.
- Runtime signals include correct event-driven transitions in local-node and hardware state machines, and accurate stats increments/decrements under error paths.
