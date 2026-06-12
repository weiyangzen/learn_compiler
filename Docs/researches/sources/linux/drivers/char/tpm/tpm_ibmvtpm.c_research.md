# Research: sources/linux/drivers/char/tpm/tpm_ibmvtpm.c

## Purpose
- Implements the IBM Power virtual TPM transport over the VIO CRQ interface.
- Bridges TPM commands onto hypervisor-backed command/response queues and DMA buffers.

## Important APIs and Data Structures
- `struct ibmvtpm_dev` from the header holds VIO state, CRQ queue metadata, DMA handles, the RTCE command/response buffer, and synchronization primitives.
- `ibmvtpm_send_crq()` and `ibmvtpm_send_crq_word()` marshal CRQ messages into hypervisor calls.
- `tpm_ibmvtpm_send()` copies a TPM frame into the RTCE buffer and posts a `VTPM_TPM_COMMAND` CRQ.
- `ibmvtpm_interrupt()` drains CRQ responses and dispatches them through `ibmvtpm_crq_process()`.
- `tpm_ibmvtpm_probe()` allocates the CRQ page, maps DMA, registers IRQs and interrupts, performs CRQ init/version/RTCE-size handshakes, and registers the chip.

## Control Flow
- Probe allocates the TPM chip and driver state, maps the CRQ ring, registers it with the hypervisor, enables interrupts, and sends initialization plus capability CRQs.
- The interrupt handler processes init-complete, version, RTCE-size, and TPM-command responses, waking waiters as data becomes available.
- Send waits for any earlier command to finish, copies the request into the RTCE DMA buffer, marks `tpm_processing_cmd`, then posts the CRQ and retries once across `H_CLOSED` by resuming the CRQ.
- Receive copies the response bytes from the RTCE buffer and clears `res_len`.
- Suspend and resume use dedicated CRQ control messages and VIO interrupt re-enable logic.

## Dependencies
- Depends on PowerPC VIO, hypervisor calls (`H_SEND_CRQ`, `H_REG_CRQ`, `H_FREE_CRQ`, `H_ENABLE_CRQ`), DMA mapping, and waitqueues/spinlocks.
- Uses the TPM core only as a command frontend; almost all transport semantics are Power-specific.

## Integration Points
- Registers as a `vio_driver` matching `"IBM,vtpm"` / `"IBM,vtpm20"`.
- Uses `TPM_OPS_AUTO_STARTUP` TPM ops, so the core performs normal TPM bring-up after the virtual transport is ready.
- `tpm_ibmvtpm_get_desired_dma()` exposes DMA appetite to the VIO layer.

## Risks
- Initialization depends on asynchronous CRQ responses arriving within one second for RTCE buffer setup.
- `tpm_processing_cmd` is effectively single-threaded transport state; any missed wakeup or stale flag can stall the device.
- Cleanup crosses IRQ, hypervisor CRQ, DMA, and chip teardown paths, so partial-probe failures are easy places for leaks or ordering bugs.
- The code uses a global one-command-at-a-time model and assumes the host side preserves message ordering.

## Test/Build Signals
- Build signal: presence of a VIO driver table, PM ops, and module init/exit hooks.
- Runtime signal: logs for CRQ initialization, version/RTCE negotiation, and timeout or hypervisor-call failures.
- Integration signal: TPM 2.0 mode is inferred from the VIO compatibility string, so successful probe should produce a normal TPM chip with the right flag set.
