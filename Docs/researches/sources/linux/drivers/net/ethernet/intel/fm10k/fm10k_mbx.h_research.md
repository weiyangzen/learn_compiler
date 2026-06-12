# Research: sources/linux/drivers/net/ethernet/intel/fm10k/fm10k_mbx.h

## Purpose

`fm10k_mbx.h` defines the fm10k mailbox protocol interface shared by mailbox implementation and hardware users. It describes PF/VF and switch-manager mailbox registers, header bit layouts, protocol states, message types, FIFO sizing, error values, operation callbacks, mailbox state storage, and the public initialization functions.

## Important APIs/data structures

- Register macros:
  - PF/VF mailbox registers include `FM10K_MBMEM()`, `FM10K_MBMEM_VF()`, `FM10K_MBMEM_SM()`, `FM10K_MBMEM_PF()`, `FM10K_MBX()`, `FM10K_MBICR()`, and `FM10K_GMBX`.
  - VF mailbox registers include `FM10K_VFMBX`, `FM10K_VFMBMEM()`, `FM10K_VFMBMEM_LEN`, and `FM10K_VFMBMEM_VF_XOR`.
- Mailbox interrupt/control bits: `FM10K_MBX_REQ`, `FM10K_MBX_ACK`, interrupt indication bits, interrupt enable/disable bits, and global request/ack interrupt bits.
- State machine: `enum fm10k_mbx_state` defines `FM10K_STATE_CLOSED`, `FM10K_STATE_CONNECT`, `FM10K_STATE_OPEN`, and `FM10K_STATE_DISCONNECT`.
- PF/VF header helpers: `FM10K_MSG_HDR_FIELD_SET()` and `FM10K_MSG_HDR_FIELD_GET()` encode/decode type, tail, head, reserved, CRC, connect size, and error number fields.
- Message types: `enum fm10k_msg_type` defines data, connect, disconnect, and error headers.
- Switch-manager FIFO header fields: `FM10K_MSG_SM_*` shifts/sizes, `FM10K_SM_MBX_VERSION`, and `FM10K_SM_MBX_FIFO_LEN`.
- Error encoding: `FM10K_MBX_ERR()` maps visible mailbox protocol errors into negative Linux-style values, with named errors such as no mailbox, no space, head/tail, source, type, size, busy, reserved field, and CRC.
- `struct fm10k_mbx_ops` is the callback table used by higher layers.
- `struct fm10k_mbx_fifo` stores a ring buffer pointer plus head, tail, and size.
- `struct fm10k_mbx_info` stores callback ops, TLV handlers, Rx/Tx FIFOs, timeout/delay, register offsets, header/lock scratch state, indices, CRC/version fields, state, test result, statistics, and the embedded FIFO buffer.
- Public prototypes: `fm10k_pfvf_mbx_init()` and `fm10k_sm_mbx_init()`.

## Control flow

This header does not execute control flow, but it documents the intended mailbox state transitions. A mailbox starts closed with interrupts disabled. `connect()` moves it to connect, where a connect header advertises maximum message size and waits for a compatible peer. Data or matching connect headers move it to open. `disconnect()` moves open mailboxes to disconnect while they drain or wait for the peer, then the implementation eventually returns to closed/connect depending on protocol events.

PF/VF headers combine message type, local tail, remote head, and either CRC, connect size, or error number. Switch-manager headers use local tail, version, remote head, and error flag fields instead. The implementation in `fm10k_mbx.c` interprets these definitions to copy data between software FIFOs and hardware mailbox memory.

## Dependencies

- Includes `fm10k_type.h` for hardware types and `fm10k_tlv.h` for mailbox TLV message definitions.
- Forward-declares `struct fm10k_mbx_info` before callback signatures.
- Exposes register offsets and constants consumed by mailbox implementation, PCI interrupt paths, and hardware-specific PF/VF/SM code.

## Integration points

- `fm10k_mbx.c` implements all callbacks described by `struct fm10k_mbx_ops` and fills `struct fm10k_mbx_info`.
- Higher-level driver code uses `struct fm10k_mbx_info` through hardware structures and calls the function pointers rather than directly manipulating FIFOs.
- Hardware-specific code uses the register macros to address PF/VF and switch-manager mailbox regions.
- TLV message handler arrays referenced by `msg_data` integrate mailbox transport with command-specific PF, VF, and switch-manager message processing.

## Risks

- Header bitfield sizes and shifts are protocol ABI. Any incorrect shift, mask, or enum value will make peers reject messages or corrupt head/tail interpretation.
- FIFO sizes are selected so masking and message maximums work as power-of-two-minus-one style values. Changing `FM10K_MBX_TX_BUFFER_SIZE`, `FM10K_MBX_RX_BUFFER_SIZE`, or message MTU constants requires auditing arithmetic in `fm10k_mbx.c`.
- Mailbox error values are intentionally in a visible negative range; renumbering can collide with other Linux errors or obscure protocol diagnostics.
- The same `local` and `remote` fields represent CRC seeds for PF/VF and version negotiation for SM mailboxes, so readers must interpret them by mailbox type.
- Comments describe protocol invariants that implementation code relies on, including invalid head/tail values and state transition behavior.

## Test/build signals

- Build signal: this header must remain self-consistent with `fm10k_mbx.c` field names, callback signatures, and public initializer prototypes.
- Static review signal: any change to register macros, header field layout, FIFO sizes, or state/message enums should be paired with mailbox protocol tests or hardware validation.
- Runtime signal: protocol errors named here surface through mailbox error replies and stats in `struct fm10k_mbx_info`.
- No test or build commands were run for this research pass.
