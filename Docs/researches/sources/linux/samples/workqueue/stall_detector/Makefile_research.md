# Research: sources/linux/samples/workqueue/stall_detector/Makefile

## Purpose
This makefile declares the workqueue stall detector sample as an external-style kernel module object.

## Important APIs/data structures
It uses `obj-m += wq_stall.o`, marking `wq_stall.c` for module build rather than built-in linkage.

## Control flow
Kbuild expands `obj-m` through `scripts/Makefile.build`, compiles `wq_stall.o`, emits module metadata through modpost, and links `wq_stall.ko` during module finalization.

## Dependencies
It depends on the kernel module build machinery and the source file's workqueue/module APIs.

## Integration points
The makefile is the build declaration used by commands such as `make -C <kernel tree> M=samples/workqueue/stall_detector modules`.

## Risks
Because this module intentionally creates a workqueue stall, the build declaration should not be changed to built-in casually.

## Test/build signals
A module build should emit `wq_stall.ko`; loading it is the runtime test path.
