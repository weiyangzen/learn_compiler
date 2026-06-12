# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc7_qm_regs.h

## Purpose
This auto-generated header defines the MMIO register map for the Gaudi `TPC7_QM` block, the queue manager associated with TPC7. It provides the address constants needed to configure producer queues, completion queues, command processor state, arbitration, error handling, clock-gating, and indirect gateway access for that engine-local scheduler.

## Important APIs/data structures
There are no functions or structs; the interface is the `mmTPC7_QM_*` constant namespace.

Important register groups:
- `GLBL_*`: global queue-manager configuration, protection, secure/non-secure properties, status, and message enables.
- `PQ_*`: producer queue base, size, producer/consumer indices, configuration, AXI user properties, and status for queue slots `0..3`.
- `CQ_*`: completion queue configuration, status, pointers, transfer sizes, and control for queue slots `0..4`.
- `CP_*`: command-processor registers, including current instruction pointers, barrier/fence-related state, and status.
- `AWUSER`/`ARB_*`: arbitration and AXI-side controls, including master credit status and error reporting.
- `CGM_*`, `LOCAL_RANGE_*`, rate-limiter, `GLBL_AXCACHE`, and indirect APB gateway registers: power/performance and debug or reachability controls.

## Control flow
The header contains no code, but the register families imply a standard queue-manager workflow:
1. Initialize global QM configuration and protection/security properties.
2. Program PQ and CQ base addresses, sizes, and queue-specific attributes.
3. Update producer indices as packets are posted.
4. Hardware advances consumer/completion state and exposes it via `CI`, `STS`, and CQ pointer registers.
5. Arbitration, credit, and error registers surface pressure or faults.
6. Optional indirect gateway and debug registers support diagnostics or secondary access paths.

The late-file `ARB_ERR_*`, `GLBL_ERR_*`, and `MEM_INIT_BUSY` registers indicate initialization and fault-handling paths are first-class parts of the block.

## Dependencies
Direct dependencies:
- None inside the file beyond the preprocessor.

Implicit dependencies:
- Driver MMIO helpers and queue-management code.
- Companion mask headers, such as Gaudi QM mask definitions, to encode bitfields for these addresses.
- Packet-format headers used to populate the producer queues.

## Integration points
- Gaudi packet submission code that writes descriptors into PQ memory and rings doorbells via producer indices.
- Completion-handling code that watches CQ pointers and status.
- Security/protection setup paths, because the file exposes secure and non-secure property registers.
- Error management and reset/debug code through arbitration, global error, and indirect APB access registers.

This header integrates naturally with Gaudi packet-format definitions and with mask macros that encode register fields, but those semantics live outside this file.

## Risks
- Wrong queue-slot selection or mismatch between PQ/CQ register families can corrupt command submission state.
- The header provides addresses but not field encodings, so caller bugs around bit packing are not prevented here.
- Since this is TPC7-specific, accidental reuse for another engine instance would target the wrong MMIO aperture.
- The presence of secure/non-secure properties means misconfiguration could have protection or isolation consequences.

## Test/build signals
- Build-time signal is limited to successful preprocessing/compilation of includers.
- Runtime validation would come from QM bring-up tests, packet submission tests, completion-path tests, and error injection that exercises `ARB_ERR_*` and `GLBL_ERR_*`.
- The `MEM_INIT_BUSY` register suggests hardware-init sequencing exists, but this file alone does not enforce it.

