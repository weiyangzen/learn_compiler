# Research: sources/linux/drivers/nvme/host/auth.c

## Purpose
`host/auth.c` implements host-side NVMe over Fabrics DH-HMAC-CHAP authentication and secure concatenation for generated TLS PSKs.

## Important APIs/Data Structures
- `struct nvme_dhchap_queue_context` tracks per-queue authentication state: work item, controller, DH transform, transformed keys, message buffer, qid, status, sequence numbers, selected hash/DH group, challenges, response, public/session keys, and authenticated flag.
- Exported lifecycle APIs include `nvme_auth_negotiate()`, `nvme_auth_wait()`, `nvme_auth_revoke_tls_key()`, `nvme_auth_init_ctrl()`, `nvme_auth_stop()`, and `nvme_auth_free()`.
- Module-level init/exit helpers `nvme_init_auth()` and `nvme_exit_auth()` create/destroy the auth workqueue, buffer cache, and mempool.

## Control Flow
Controller init parses host/controller DHCHAP secrets and allocates queue contexts. Negotiation queues per-queue work. Auth work sends NEGOTIATE, receives and validates CHALLENGE, processes selected hash/DH group, performs DH exponentiation if needed, computes the host response, sends REPLY, receives SUCCESS1, optionally verifies controller response and sends SUCCESS2, then marks the queue authenticated. On failure it sends FAILURE2 when possible. Secure concatenation on admin queue derives a generated PSK/digest/TLS PSK and refreshes the NVMe keyring entry.

## Dependencies
The file depends on NVMe fabrics command submission, common NVMe auth helpers, common keyring helpers, Linux crypto KPP, blk request queues, workqueues, slab cache/mempool, random challenges, CRC/base64 headers, and controller option fields.

## Integration Points
`host/Makefile` includes this file in `nvme-core` when `CONFIG_NVME_HOST_AUTH` is set. Fabrics transports call negotiation/wait around queue connection. Secure concatenation updates `ctrl->opts->tls_key` for NVMe/TCP TLS use.

## Risks
Authentication is a multi-step protocol where transaction IDs, hash lengths, selected DH groups, and sequence numbers must match the peer. Sensitive buffers require cleanup after each wait/free. Queue-context reuse must not carry stale keys or challenges. The local source snapshot contains duplicated fields/comments and an extra brace in challenge processing, so compile validation is essential.

## Test/Build Signals
Signals include host-auth builds, connection to fabrics targets requiring DHCHAP, invalid key/hash/DH group failure paths, bidirectional authentication, reauthentication work, secure concatenation TLS-key refresh, and mempool/workqueue cleanup on controller removal.
