# Research: sources/linux/arch/sparc/include/uapi/asm/oradax.h

## Purpose
Defines the Oracle DAX userspace API for command submission/completion control blocks.

## Important APIs/Data Structures
- `struct dax_command` selects a command (`CCB_KILL`, `CCB_INFO`, `CCB_DEQUEUE`) and completion-area offset.
- `struct ccb_kill_result`, `struct ccb_info_result`, `struct ccb_exec_result`, and `union ccb_result` define returned state.
- Constants such as `DAX_MMAP_LEN`, `DAX_MAX_CCBS`, `DAX_CCB_BUF_MAXLEN`, `DAX_SUBMIT_*`, `DAX_CCB_*`, and `DAX_KILL_*` define queue sizing and result/status semantics.

## Control Flow
Userspace mmaps a completion area of fixed size, submits DAX operations, and later interprets completion slots or issues control commands described by `struct dax_command`. The status constants define the post-submission control flow for retries, busy conditions, or lookup results.

## Dependencies
Depends on `<linux/types.h>` only.

## Integration Points
Consumed by the Oracle DAX driver stack and any user-level runtime that speaks to that accelerator interface.

## Risks
This is a specialized hardware ABI with fixed mmap size and queue cardinality assumptions. Status codes must remain in sync with kernel/hypervisor definitions, as the comments note for `DAX_CCB_*` and kill actions.

## Test/Build Signals
Build signal is exported-header compile coverage. Runtime validation is successful DAX mmap and command/result interpretation.
