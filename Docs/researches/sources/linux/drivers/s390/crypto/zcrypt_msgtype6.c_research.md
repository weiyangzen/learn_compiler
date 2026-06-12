# Research: sources/linux/drivers/s390/crypto/zcrypt_msgtype6.c

## Purpose
This file implements zcrypt message type 6 operations for CEXxC CCA coprocessors and CEXxP EP11 processors. It converts RSA, generic CCA CPRB, EP11 CPRB, and random-number requests into type 6 AP messages, handles type 86 replies, maps errors, and registers both default CCA and EP11 operation variants.

## Important APIs/Data Structures
Important structures include `function_and_rules_block`, static `CPRBX` templates, `type86_fmt2_msg`, `type86x_reply`, and `type86_ep11_reply`. Public helpers are `speed_idx_cca()`, `speed_idx_ep11()`, `prep_cca_ap_msg()`, `prep_ep11_ap_msg()`, and `prep_rng_ap_msg()`. Internal send operations populate `zcrypt_msgtype6_ops` with RSA, `send_cprb`, and RNG handlers, and `zcrypt_msgtype6_ep11_ops` with `send_ep11_cprb`.

## Control Flow
RSA conversion builds type 6 headers, CPRBX blocks, function/rule blocks, copies user input, and appends encoded key material from CCA key helpers. Generic CCA XCRB preparation imports the caller CPRB/data blocks, derives function code/domain, sets AP message usage/admin/special flags, and records response type. EP11 preparation imports an EP11 CPRB payload, parses its function and domain tags, and sets usage/admin flags from EP11 CPRB flags. Send paths update the usage domain, cap reply lengths to the queue buffer, queue the AP message, wait for completion, cancel on interruption, convert type 86 replies, and suppress retries for administrative requests. RNG preparation builds an RL/RANDOM CPRB and copies returned random bytes from the second reply data segment.

## Dependencies
The file depends on AP bus queueing, zcrypt API structures, zcrypt error conversion, message type 6 header structures, user-copy wrappers, CCA key encoding helpers, atomic PSMID generation, completions, and debug/error reporting.

## Integration Points
CEX4 queue probing selects the default variant for CCA queues and EP11 variant for EP11 queues. CCA and EP11 misc helpers call through zcrypt send APIs that ultimately use these preparation and send paths. The RNG operation integrates with zcrypt queue registration when `.rng` is present.

## Risks
Length and overflow checks around aligned CPRB/data lengths are critical. Response conversion marks queues offline for unknown or structurally invalid replies, affecting device availability. EP11 payload parsing assumes specific ASN.1 length formats and header placement. Administrative requests intentionally convert `-EAGAIN` to `-EIO`, changing retry behavior.

## Test/Build Signals
`zcrypt_msgtype6_init()` registers two operation variants. Build requires type 6 structures and zcrypt core operation registration. Runtime tests should cover RSA MEX/CRT, generic CCA CPRB, EP11 CPRB, RNG, malformed replies, oversized reply buffers, and admin retry suppression.
