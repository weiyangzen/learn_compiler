# Research: sources/linux/drivers/s390/crypto/zcrypt_msgtype50.c

## Purpose
This file implements zcrypt message type 50 operations for CEXxA accelerator cards. It converts user RSA modular exponentiation and CRT requests into type 50 AP messages, queues them to AP hardware, receives type 80 replies, copies results back to user space, and registers the message type operation table.

## Important APIs/Data Structures
Internal message structures include `type50_hdr`, `type50_meb1_msg`, `type50_meb2_msg`, `type50_meb3_msg`, `type50_crb1_msg`, `type50_crb2_msg`, `type50_crb3_msg`, and `type80_hdr`. Public helper APIs are `get_rsa_modex_fc()` and `get_rsa_crt_fc()`, which classify input size into request function classes. The registered `zcrypt_ops` supplies `.rsa_modexpo` and `.rsa_modexpo_crt`.

## Control Flow
RSA MEX and CRT conversion choose the smallest message format that can hold the input length, zero the AP message, set type/format headers, right-align modulus/exponent/message or CRT parameters, and copy user data into the message. Send paths set a unique PSMID, initialize completion, queue the AP message, wait interruptibly, cancel on signal, and convert the response if the AP message succeeded. Reply receive copies type 80 replies into the request buffer after length checks or stores an error header for non-type-80 replies. Response conversion routes type 82/88 through `convert_error()` and type 80 through `convert_type80()`.

## Dependencies
The file depends on AP bus queueing/cancel/completion behavior, zcrypt API structures, user-copy helpers, atomic counters, `zcrypt_error.h`, and `zcrypt_msgtype50.h`.

## Integration Points
CEX4-family queue probe selects this operation table for accelerator queues through `zcrypt_msgtype(MSGTYPE50_NAME, MSGTYPE50_VARIANT_DEFAULT)`. Higher-level zcrypt RSA dispatch calls the registered operations after selecting a queue.

## Risks
Message formats use fixed maximum operand slots and right alignment, so incorrect length checks would corrupt requests. CRT paths use `MSGTYPE_ADJUSTMENT` offsets for selected operands. A too-short type 80 reply marks the queue offline and returns `-EAGAIN`, which affects availability. User-copy failures must abort before queueing.

## Test/Build Signals
Module metadata and `zcrypt_msgtype50_init()`/`exit()` register the operation table. Build requires the type 50 header declarations and zcrypt core registration APIs. Runtime validation needs RSA MEX/CRT requests at 1K, 2K, and 4K boundaries and error reply handling.
