# Research: sources/linux/include/linux/dqblk_v2.h

## Purpose
This header maps v2/vfsv0 quota update block accounting to the generic quota tree constants.

## Important APIs/data structures
- `V2_INIT_ALLOC`, `V2_INIT_REWRITE`, `V2_DEL_ALLOC`, and `V2_DEL_REWRITE` alias the corresponding `QTREE_*` constants from `dqblk_qtree.h`.

## Control flow
Quota v2 code includes this header to use qtree-derived reservation estimates. There are no functions or direct runtime branches in the header.

## Dependencies
It depends on `linux/dqblk_qtree.h`.

## Integration points
This is a thin integration point between the v2 quota format and the shared qtree quota implementation.

## Risks
Any change to qtree update costs propagates directly to v2 through these aliases. Callers must not assume the v2 constants are independent from qtree behavior.

## Test/build signals
Compile coverage verifies the qtree include path. Runtime signals are successful v2 quota metadata updates using the qtree backend.
