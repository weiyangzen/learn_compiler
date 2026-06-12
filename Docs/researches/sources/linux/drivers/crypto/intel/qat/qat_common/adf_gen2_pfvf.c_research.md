# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen2_pfvf.c

## Purpose
This file implements the generation-2 PF/VF mailbox transport over shared 32-bit CSRs. It handles interrupt masking, PF-to-VF and VF-to-PF send/receive paths, collision detection, compatibility handling, and ops-table initialization.

## Important APIs/Data Structures
- `struct pfvf_gen2_params`: bundles offsets, locks, bit positions, notification policy, and compatibility version for a transaction direction.
- Interrupt helpers: `adf_gen2_enable_vf2pf_interrupts()`, `adf_gen2_disable_all_vf2pf_interrupts()`, `adf_gen2_disable_pending_vf2pf_interrupts()`.
- Core transport: `adf_gen2_pfvf_send()` and `adf_gen2_pfvf_recv()`.
- Direction-specific wrappers: `adf_gen2_pf2vf_send/recv()` and `adf_gen2_vf2pf_send/recv()`.
- Ops registration: `adf_gen2_init_pf_pfvf_ops()` and `adf_gen2_init_vf_pfvf_ops()`.

## Control Flow
Send path: encode a `pfvf_message`, shift it into the local CSR half, stamp the remote in-use pattern, and lock the shared CSR. If the remote side still owns the register, the code retries with sleeps. After writing the message plus interrupt bit, it polls for ACK by waiting for the interrupt bit to clear. Notification messages have special collision detection rules, and older compatibility versions require the sender to clear the in-use pattern after ACK. Receive path: verify the interrupt bit, extract the relevant 16-bit half, ignore legacy non-system messages, decode via `adf_pfvf_message_of()`, optionally clear the in-use pattern for fast-ACK peers, then ACK by clearing the interrupt bit.

## Dependencies
The file depends on generic PF/VF protocol helpers (`adf_pfvf_msg.h`, `adf_pfvf_pf_proto.h`, `adf_pfvf_vf_proto.h`, `adf_pfvf_utils.h`), mutexes and poll helpers from the kernel, and PMISC CSR access via `adf_common_drv.h`.

## Integration Points
The two initializer functions are the key handoff into the wider SR-IOV layer. They populate `struct adf_pfvf_ops` so common PF/VF code can use a uniform interface while this file hides the gen2 wire format, interrupt source encoding, and compatibility quirks.

## Risks
The shared-register protocol is fragile by design. Lost ownership, collision windows, and ACK timeouts all turn into `-EBUSY` or logged anomalies. Compatibility logic depends on correctly identifying notification types and version thresholds. Because interrupts are masked/unmasked with hardware race workarounds, mistakes here could lose mailbox interrupts under load.

## Test/Build Signals
This file is only meaningful under `CONFIG_PCI_IOV` and exports both PF and VF ops initializers. The presence of retry delays, `read_poll_timeout()`, and explicit spurious-interrupt logging shows the expected runtime validation is protocol robustness on real SR-IOV traffic rather than standalone unit tests.
