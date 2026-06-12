# Research: sources/linux/drivers/crypto/inside-secure/eip93/eip93-regs.h

## Purpose
- Defines the EIP93 MMIO register map, bitfield encodings, descriptor layout, SA record layout, and saved-state layout used by the entire EIP93 driver.
- Functions as the hardware contract layer between the Linux driver code and the packet engine.

## Important APIs/Data Structures
- Register macros cover packet-engine control/status, ring configuration, endian setup, clock gating, capability discovery, interrupt control, and SA/state command fields.
- `struct sa_record` models the hardware security association record, including command words, key slots, inner/outer digest storage, sequence fields, and RFC3686 nonce.
- `struct sa_state` stores saved IV, byte counters, and digest state that the engine writes back across chained requests.
- `struct eip93_descriptor` is the 8-word command/result descriptor format used in the coherent command and result rings.
- Special `user_id` split macros define the driver's 16-bit descriptor flags plus 16-bit async-request ID mapping scheme.

## Control Flow
- The header itself is declarative, but its field definitions drive all runtime control flow in the implementation: SA programming, descriptor submission, interrupt acknowledgement, result ownership polling, and error translation all decode these bitfields.
- The `user_id` partitioning is especially important because `eip93-common.c` writes it during submission and `eip93-main.c` decodes it during completion.

## Dependencies
- Depends on Linux bitfield helpers like `GENMASK()` and `FIELD_PREP()` being available in consumers.
- Is consumed by every EIP93 implementation unit and by no higher-level abstraction layer; this is the lowest-level hardware-facing header in the subset.

## Integration Points
- `eip93-common.c` uses `struct sa_record`, `struct sa_state`, and descriptor macros to program hardware work items.
- `eip93-main.c` uses ring, interrupt, and result-status definitions to initialize the engine and drain completions.
- Algorithm frontend files use SA command encodings and digest-length constants when tailoring the generic SA template to cipher, AEAD, or hash modes.

## Risks
- The header encodes packed on-wire/on-device structures; any field reordering, alignment change, or incorrect assumption about endianness would corrupt hardware communication.
- The comment on `user_id` highlights a 64-bit portability workaround: requests cannot be identified by raw pointer, so the implementation depends on the 16-bit IDR indirection scheme staying consistent.
- Several macros contain hardware-specific naming quirks such as `CHIPER` rather than `CIPHER`; callers must use the exact misspelled symbols, which makes mechanical cleanup risky.

## Test/Build Signals
- Build correctness is visible through broad compile usage: if these definitions drift, multiple EIP93 files fail immediately or miscompile together.
- Runtime signals include successful hardware revision/capability reads, valid descriptor ownership transitions, and sane error-code translation from result descriptors.
