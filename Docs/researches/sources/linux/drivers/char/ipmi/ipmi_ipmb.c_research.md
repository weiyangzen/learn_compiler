# Research: sources/linux/drivers/char/ipmi/ipmi_ipmb.c

## Purpose
Implements a host-side IPMI transport that runs over the IPMB bus. It registers as an OpenIPMI SMI, receives inbound IPMB frames via I2C slave callbacks, transmits requests/responses from a dedicated kernel thread, and supports both normal IPMI messaging and IPMB-direct messages.

## Important APIs/Data Structures
- `struct ipmi_ipmb_dev`: OpenIPMI interface pointer, master/slave I2C clients, handler vtable, readiness state, sequence tracking, send/receive buffers, worker-thread semaphores, and outstanding message pointers.
- Receive helpers: `valid_ipmb()`, `ipmi_ipmb_check_msg_done()`, `ipmi_ipmb_slave_cb()`.
- Transmit helpers: `ipmi_ipmb_format_for_xmit()`, `ipmi_ipmb_send_response()`, `ipmi_ipmb_thread()`.
- OpenIPMI hooks in `handlers`: `start_processing`, `shutdown`, `sender`, `request_events`.

## Control Flow
- Probe loads DT/module parameters for BMC address and retry policy, optionally creates a separate slave I2C client, registers the slave callback, starts the transmit kernel thread, and registers an SMI with `ipmi_register_smi()`.
- Incoming I2C slave events build a frame in `rcvmsg`; completion on write-start/read-request/stop triggers `ipmi_ipmb_check_msg_done()`, which validates checksums, classifies the frame as command or response, matches responses to `working_msg`, and reports messages to OpenIPMI.
- Outbound messages are queued through `ipmi_ipmb_sender()`. The worker thread formats the frame, transmits it, waits for a matching response if the message was a command, retries on timeout up to `max_retries`, and eventually synthesizes timeout/bus-error completions back into OpenIPMI.

## Dependencies
- I2C master and slave APIs, kthread/semaphore infrastructure, OpenIPMI SMI registration APIs, DT parsing, IPMB checksum helpers.

## Integration Points
- I2C driver `ipmi-ipmb` with OF compatible of the same name.
- Acts as a full OpenIPMI transport, unlike `ipmb_dev_int.c`, which is a userspace-facing slave interface.

## Risks
- The transmit path assumes only one queued `next_msg` and one `working_msg`; there is no deeper queueing.
- Sequence matching and response ownership are subtle, especially around races between timeout and late slave-callback completion.
- The code rejects transfers longer than 32 bytes on transmit, reflecting transport limitations that higher layers must respect.

## Test/Build Signals
- Build requires `CONFIG_IPMI_IPMB`, `I2C`, and `I2C_SLAVE`.
- Functional testing should cover direct-message mode, normal request/reply mode, retry behavior, late responses, and separate-slave-adapter configurations.
