# Research: sources/linux/fs/ocfs2/dlm/dlmdomain.h

## Purpose
`dlmdomain.h` exposes minimal domain-state helpers and the global domain registry lock/list to other DLM files.

## Important APIs/Data Structures
- `extern spinlock_t dlm_domain_lock` and `extern struct list_head dlm_domains` expose the global domain registry.
- `dlm_joined(struct dlm_ctxt *dlm)` checks whether a context is in `DLM_CTXT_JOINED`.
- `dlm_shutting_down(struct dlm_ctxt *dlm)` checks whether a context is in `DLM_CTXT_IN_SHUTDOWN`.
- `dlm_fire_domain_eviction_callbacks(struct dlm_ctxt *dlm, int node_num)` notifies registered filesystem eviction callbacks.

## Control Flow
The inline state checks acquire `dlm_domain_lock`, inspect `dlm->dlm_state`, release the lock, and return a boolean integer. The eviction callback declaration is implemented in `dlmdomain.c`.

## Dependencies
- Requires `struct dlm_ctxt` and DLM context state constants from common DLM headers.
- Uses Linux spinlock and list types through callers' includes.

## Integration Points
- Debug and core DLM code include this header when they need safe domain-state checks or eviction notification.
- The exported registry symbols are defined in `dlmdomain.c` and used by code that must coordinate with domain lifetime.

## Risks
- Exposing `dlm_domain_lock` and `dlm_domains` gives other files direct access to global lifetime state; users must preserve lock ordering from `dlmdomain.c`.
- The inline helpers only distinguish exact states. Code that treats shutdown as joined should use `dlm_domain_fully_joined()` from `dlmdomain.c`, not these helpers.

## Test/Build Signals
- Compile signals catch mismatch with `struct dlm_ctxt` state field names or missing state constants.
- Behavioral signals are indirect: code using `dlm_joined()`/`dlm_shutting_down()` should be exercised during join and unregister transitions.
