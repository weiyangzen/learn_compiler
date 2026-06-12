# Research: sources/linux/drivers/soc/fsl/qbman/qman_test.h

## Purpose
This header provides the small shared interface for the QMan test module and test implementations. It imports private QMan definitions and declares the two test entry points.

## Important APIs/Data Structures
The header declares `int qman_test_stash(void);` and `int qman_test_api(void);`. It does not define new data structures. Including `qman_priv.h` gives both test files access to QMan private APIs, portal configuration, allocator helpers, and public QMan structures.

## Control Flow
There is no runtime control flow in this header. Its declarations allow `qman_test.c` to call the two test bodies conditionally, and allow the test implementations to share the same private QMan environment.

## Dependencies
The direct dependency is `qman_priv.h`, which pulls in DPAA/QMan internals and Linux DMA/IOMMU-related definitions. This means test code is coupled to internal implementation details rather than only the public QMan API.

## Integration Points
`qman_test.c`, `qman_test_api.c`, and `qman_test_stash.c` include this header. It is the test-only boundary for compiling the module entry point against the selected test cases.

## Risks
Because the header exposes private internals to tests, changes in `qman_priv.h` can break test compilation even if public QMan APIs remain stable. The minimal declarations keep the header simple, but there is no compile-time indication of which config symbol enables which function.

## Test/Build Signals
Successful build proves both test implementation files provide the declared symbols when their configs are selected. Runtime behavior is entirely in the test C files.
