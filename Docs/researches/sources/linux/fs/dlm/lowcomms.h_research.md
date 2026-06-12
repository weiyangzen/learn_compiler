# Research: sources/linux/fs/dlm/lowcomms.h

## Purpose
This header defines the public boundary of DLM low-level communications and size limits shared with midcomms.

## Important APIs/Data Structures
It defines `DLM_MIDCOMMS_OPT_LEN`, `DLM_MAX_APP_BUFSIZE`, `CONN_HASH_SIZE`, and the simple `nodeid_hash()` helper. It declares lifecycle APIs (`dlm_lowcomms_start()`, `dlm_lowcomms_shutdown()`, `dlm_lowcomms_stop()`, `dlm_lowcomms_init()`, `dlm_lowcomms_exit()`), per-node APIs, and message allocation/commit APIs returning `struct dlm_msg`.

## Control Flow
The header has no runtime flow itself. It establishes the call sequence expected by users: initialize, start, connect/allocate/commit messages while running, close or shutdown nodes, stop workqueues, and release global structures at exit.

## Dependencies
It includes `dlm_internal.h` for DLM packet, lockspace, and buffer constants. The cache creation declarations are consumed by `memory.c`, while message APIs are implemented by `lowcomms.c`.

## Integration Points
`midcomms.c` calls the message and raw socket APIs. `member.c` calls node connect and close paths indirectly through membership changes. The buffer-size macros constrain recovery RPC payload construction in files such as `member.c` and `rcom.c`.

## Risks
The advertised `DLM_MAX_APP_BUFSIZE` subtracts midcomms option overhead from socket buffer capacity, so any protocol header size change must keep this macro synchronized. The hash helper assumes node IDs distribute well across a power-of-two bucket count.

## Test/Build Signals
Build failures would show mismatched declarations against `lowcomms.c` or missing internal types. Runtime-sensitive signals are indirect: message payloads should fit within `DLM_MAX_APP_BUFSIZE`, connection hash lookups should find node connections, and midcomms should be able to allocate and commit lowcomms messages.
