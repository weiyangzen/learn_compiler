# Research: sources/linux/scripts/kconfig/tests/err_repeated_inc/Kconfig.inc3

## Purpose
This empty include file is the target of a repeated inclusion test.

## Important APIs/Data Structures
It contains only SPDX/comment content and no Kconfig statements.

## Control Flow
The file is first included through `Kconfig.inc2` and then included again directly by `Kconfig.inc1`, which should be rejected even though the file is otherwise empty.

## Dependencies
It depends on include tracking by filename, not by parsed symbol effects.

## Integration Points
It is the repeated include target named in the expected diagnostic.

## Risks
Empty files must still be recorded as included; otherwise repeated empty includes would slip through.

## Test/Build Signals
Pass signal is nonzero `oldaskconfig` with expected repeated include message.
