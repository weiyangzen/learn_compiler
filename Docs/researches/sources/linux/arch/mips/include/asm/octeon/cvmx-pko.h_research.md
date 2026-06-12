# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-pko.h

## Purpose
This header is the public software interface to the Packet Output unit. It defines PKO status and locking abstractions, the doorbell address and command formats, and the inline send/status helpers that turn queue writes into transmitted packets.

## Important APIs/data structures
- `cvmx_pko_status_t` enumerates the user-visible outcomes for configuration and send operations.
- `cvmx_pko_lock_t` defines the three queue-access modes: no locking, POW atomic-tag locking, and command-queue ll/sc locking.
- `cvmx_pko_port_status_t` packages per-port packet/octet/doorbell counters.
- `cvmx_pko_doorbell_address_t` is the MMIO address layout used to notify PKO that new command words were queued.
- `union cvmx_pko_command_word0` is the first PKO command word. It carries segment count, total bytes, free policy, checksum insertion offset, gather mode, completion response flags, cache/endianness controls, and FAU-style register decrement side effects.
- Externs such as `cvmx_pko_initialize_global()`, `cvmx_pko_enable()`, `cvmx_pko_disable()`, `cvmx_pko_shutdown()`, `cvmx_pko_config_port()`, and the two rate-limit APIs describe the non-inline PKO lifecycle.
- `cvmx_pko_doorbell()`, `cvmx_pko_send_packet_prepare()`, `cvmx_pko_send_packet_finish()`, `cvmx_pko_send_packet_finish3()`, `cvmx_pko_get_base_queue_per_core()`, `cvmx_pko_get_base_queue()`, `cvmx_pko_get_num_queues()`, and `cvmx_pko_get_port_status()` are the main inline helpers.

## Control flow
- `cvmx_pko_doorbell()` constructs the MMIO address, performs `CVMX_SYNCWS` to ensure command data reaches memory first, and writes the command-word count to the IO address.
- `cvmx_pko_send_packet_prepare()` only does work for `CVMX_PKO_LOCK_ATOMIC_TAG`: it constructs a synthetic internal POW tag keyed by queue and performs a full tag switch using a fake WQE pointer, relying on the documented constraint that the work cannot be descheduled afterward.
- `cvmx_pko_send_packet_finish()` waits for the atomic tag switch when needed, pushes two words into the PKO command queue with optional command-queue locking, rings the doorbell on success, and maps command-queue failures to PKO status codes.
- `cvmx_pko_send_packet_finish3()` is the same pattern for three-word commands that include a completion/WQE address.
- Queue lookup helpers compute per-port queue bases from port ranges and model families, returning `CVMX_PKO_ILLEGAL_QUEUE` for unmapped ports.
- `cvmx_pko_get_port_status()` writes `CVMX_PKO_REG_READ_IDX`, reads indirect packet and octet counters, optionally clears them by writing back the port number into the count registers, then reads the per-base-queue doorbell count using different debug-register layouts on CN3xxx versus later chips.

## Dependencies
- Includes `cvmx-fpa.h`, `cvmx-pow.h`, `cvmx-cmd-queue.h`, and `cvmx-pko-defs.h`.
- Depends on CSR helpers, IO write helpers, memory barriers, POW tag-switch primitives, queue-write helpers, and model-detection macros.
- Uses `union cvmx_buf_ptr` and `struct cvmx_wqe` from other Octeon headers.

## Integration points
- This is the boundary between software packet producers and the PKO hardware scheduler.
- Integrates directly with POW when atomic-tag locking is selected.
- Integrates with the shared command-queue subsystem through `cvmx_cmd_queue_write2/3`.
- Queue-base calculations tie PKO to platform port numbering and therefore to board/helper topology code.

## Risks
- The atomic-tag locking path intentionally uses a fake WQE pointer; misuse outside the documented non-deschedulable path would be unsafe.
- Packet ordering guarantees depend on locking mode. `CVMX_PKO_LOCK_CMD_QUEUE` gives exclusion but not the same ordering semantics as atomic-tag locking.
- `cvmx_pko_get_port_status()` mutates indirect-read state and may clear counters, so callers must serialize access if multiple observers exist.
- Queue calculations are port-range based and model-specific; bad port numbering can silently send traffic to the wrong queue or an illegal queue.

## Test/build signals
- Build signal: this header exercises a broad swath of the Octeon support stack, so missing POW or command-queue APIs show up quickly.
- Runtime signal: successful enqueue plus doorbell increment, advancing counters, and absence of command-queue errors validate the send path.
- Concurrency signal: output corruption or reordering under load should be investigated first through the chosen `cvmx_pko_lock_t` mode and the prepare/finish pairing contract.
