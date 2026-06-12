# Research: sources/linux/drivers/scsi/aic7xxx/queue.h

## Purpose
This header is a local copy of BSD queue macros used by the aic7xxx assembler and driver support code. It provides intrusive singly linked lists, singly linked tail queues, doubly linked lists, tail queues, and circular queues without requiring the host system BSD headers.

## Important APIs/data structures
The major macro families are `SLIST_*`, `STAILQ_*`, `LIST_*`, `TAILQ_*`, and `CIRCLEQ_*`. Each family defines a head macro, entry macro, initializer, traversal helpers, accessors, insertion helpers, and removal helpers. `BSD_LIST_HEAD` avoids a possible naming conflict while the rest of the list family uses standard BSD names such as `LIST_ENTRY`, `LIST_INSERT_HEAD`, and `LIST_REMOVE`.

## Control flow
All behavior is macro-expanded at compile time into pointer manipulation. Insert operations adjust next and previous-link pointers depending on data structure type. Removal operations either update the head directly or traverse to find the predecessor for singly linked forms. Tail and circular queues maintain extra tail/back links to support efficient tail insertion and reverse traversal.

## Dependencies
The header is self-contained C preprocessor code and does not include Linux list APIs. It depends on users embedding the correct `*_ENTRY` field in element structures and passing the exact field name to each macro. Circular queues use `(void *)head` sentinels, matching historical BSD semantics.

## Integration points
The aicasm symbol and scanner code uses `SLIST`, `STAILQ`, and `TAILQ` for symbols, macro arguments, include stacks, scopes, and critical sections. This compatibility layer lets userland aicasm code keep its FreeBSD-derived data structures while building inside the Linux source tree. Any source including both this file and Linux `list.h` must keep the APIs distinct.

## Risks
These macros do no validation and evaluate pointer arguments directly, so misuse can corrupt memory. Singly linked removals traverse until the target element is found and will dereference invalid pointers if the target is absent. Circular queue sentinels rely on casts that can be awkward under stricter compiler diagnostics. Macro names overlap with common BSD/system headers, so include ordering can cause conflicts.

## Test/build signals
Build signals are successful compilation of aicasm and any local users without macro redefinition errors. Tests should cover empty-list initialization, head/tail insertion, removal of first/middle/last elements, forward and reverse traversal for tail/circular queues, and source files that include this header alongside other compatibility headers.
