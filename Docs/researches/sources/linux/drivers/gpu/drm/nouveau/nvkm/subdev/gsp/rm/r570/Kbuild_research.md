# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/Kbuild

## Purpose
Declares the r570 GSP-RM object files that are built into the Nouveau `nvkm` object.

## Important APIs/data structures
Adds `rm.o`, `gsp.o`, `client.o`, `fbsr.o`, `disp.o`, `fifo.o`, `gr.o`, and `ofa.o` to `nvkm-y`.

## Control flow
Kbuild has no runtime control flow. During kernel build, these lines include the r570 implementation modules in link order as part of the Nouveau driver.

## Dependencies
Depends on the surrounding Nouveau Kbuild hierarchy and the existence of each listed r570 source file. The listed object files depend on r535 shared ABI headers and helpers where reused.

## Integration points
This file is the build-system entry point for r570 RM support. Without it, the r570 API symbols would not be linked into the driver.

## Risks
Adding an object here without a source file or omitting a required r570 module causes build or link failures. Link inclusion must stay synchronized with the r570 API table.

## Test/build signals
The primary signal is a successful kernel/Nouveau build with all listed r570 objects compiled and linked. Runtime selection of r570 implementations depends on these symbols being present.
