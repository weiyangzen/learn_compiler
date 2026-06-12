# Research: sources/linux/drivers/crypto/ccp/tee-dev.h

## Purpose
Defines the TEE ring-buffer protocol structures and the minimal driver-facing API for the PSP Trusted Execution Environment interface.

## Important APIs/Data Structures
- `struct tee_init_ring_cmd` is the mailbox payload for ring initialization.
- `struct ring_buf_manager` tracks ring virtual/physical address, size, mutex, and software write pointer.
- `struct psp_tee_device` stores the owning PSP, MMIO base, TEE vdata, and ring manager.
- `enum tee_cmd_state`, `enum cmd_resp_state`, and `struct tee_ring_cmd` define the shared-memory protocol between host and Trusted OS.
- Declares `tee_dev_init()`, `tee_dev_destroy()`, and `tee_restore()`.

## Control Flow
- The header shows the protocol model clearly: mailbox commands only initialize/destroy the ring, while ordinary TEE commands are exchanged through `struct tee_ring_cmd` slots in shared memory.

## Dependencies
- Depends on PSP TEE register-layout metadata (`struct tee_vdata`) and basic device/mutex infrastructure.
- Uses fixed buffer sizes and packed layout to match firmware expectations.

## Integration Points
- Shared by `tee-dev.c` and the PSP core.
- The ring-entry layout is the ABI used by any kernel caller of `psp_tee_process_cmd()` indirectly through `tee-dev.c`.

## Risks
- The `MAX_BUFFER_SIZE` and `MAX_RING_BUFFER_ENTRIES` constants are protocol-defining values; changes require firmware coordination.
- Packed shared-memory structures are sensitive to alignment and field-order drift.

## Test/Build Signals
- `BUILD_BUG_ON(sizeof(struct tee_ring_cmd) != 1024)` in the implementation directly validates this header’s layout.
- Runtime testing of any TEE command path implicitly exercises the state and enums declared here.
