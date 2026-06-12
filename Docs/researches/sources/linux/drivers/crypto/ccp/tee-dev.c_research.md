# Research: sources/linux/drivers/crypto/ccp/tee-dev.c

## Purpose
Implements the AMD TEE/Trusted OS ring-buffer interface on top of PSP mailbox commands and shared MMIO ring pointers. It is the driver-side transport used by `psp_tee_process_cmd()` callers.

## Important APIs/Data Structures
- `tee_dev_init()`, `tee_dev_destroy()`, and `tee_restore()` manage TEE ring lifetime.
- `psp_tee_process_cmd()` is the exported command submission API for other kernel users.
- Ring-management helpers include `tee_alloc_ring()`, `tee_init_ring()`, `tee_destroy_ring()`, `tee_submit_cmd()`, and `tee_wait_cmd_completion()`.
- `struct psp_tee_device`, `struct ring_buf_manager`, and `struct tee_ring_cmd` are defined in `tee-dev.h`.

## Control Flow
- Init allocates `struct psp_tee_device`, binds MMIO and vdata, allocates a page-backed ring, builds a `tee_init_ring_cmd`, and sends `PSP_CMD_TEE_RING_INIT` via `psp_mailbox_command()`.
- If firmware reports the ring busy during init, the driver makes one recovery attempt by sending `PSP_CMD_TEE_RING_DESTROY` and retrying init.
- `psp_tee_process_cmd()` validates arguments, finds the PSP master, rejects calls if `psp_dead` is set, submits the command into the ring, waits up to `TEE_DEFAULT_RING_TIMEOUT`, copies the response back into the caller buffer, and marks the response slot as copied.
- Ring submission waits for an available entry by comparing software write pointer, hardware read pointer, and entry flags. It then writes the command in-place and notifies firmware by writing the new ring write pointer MMIO register.

## Dependencies
- Depends on `psp-dev.h` mailbox helpers and `tee-dev.h` structures/constants.
- Uses `__psp_pa()` because firmware expects raw physical addresses for the ring buffer.
- Exports `psp_tee_process_cmd()` and `psp_check_tee_status()` for other kernel code.

## Integration Points
- Initialized from PSP core when the hardware capability bit advertises TEE support.
- Publishes the TEE version sysfs attribute indirectly through PCI code that reads the `tee_vdata->info_reg`.
- Restore path is explicitly called from `psp_restore()` after system restore.

## Risks
- `psp_dead` is a global sticky failure bit; once timeouts occur, all future TEE operations fail until reinit, which is safe but can be surprising.
- Ring management depends on firmware honoring shared-memory state transitions in-place; any mismatch leaves the driver spinning or timing out.
- Physical-page allocation via `__get_free_pages()` and direct physical-address exposure make memory-lifetime errors high impact.

## Test/Build Signals
- The exported status helper and the `"tee enabled"` notice are the main runtime health signals.
- Meaningful testing should include init retry on busy status, restore/reinit behavior, ring saturation, and timeout handling.
