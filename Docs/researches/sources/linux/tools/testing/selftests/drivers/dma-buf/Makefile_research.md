# Research: sources/linux/tools/testing/selftests/drivers/dma-buf/Makefile

## Purpose
Builds the udmabuf driver selftest binary.

## Important APIs/Data Structures
Sets CFLAGS with kernel header includes, declares TEST_GEN_PROGS := udmabuf, sets top_srcdir default, and includes ../../lib.mk.

## Control Flow
The shared selftest make rules compile the local udmabuf.c source into the generated program.

## Dependencies
Depends on local udmabuf.c, kernel UAPI headers, and the drivers-level selftest lib.mk path.

## Integration Points
Adds the udmabuf test to tools/testing/selftests/drivers/dma-buf.

## Risks
The makefile itself is minimal; build failures usually come from missing headers or source/runtime assumptions in udmabuf.c.

## Test/Build Signals
Successful make produces the udmabuf test binary.
