# Research: sources/linux/include/linux/ndctl.h

## Purpose
This header bridges in-kernel NVDIMM code to the ndctl UAPI and defines a kernel-side minimum namespace size.

## Important APIs/Data Structures
- It includes `<uapi/linux/ndctl.h>` to expose ndctl command and structure definitions.
- `ND_MIN_NAMESPACE_SIZE` is defined as `PAGE_SIZE`.

## Control Flow
There is no executable flow. Compile-time inclusion makes UAPI ndctl definitions available and gives kernel code a shared lower bound for namespace sizing.

## Dependencies
The header depends on `uapi/linux/ndctl.h` and assumes `PAGE_SIZE` is available in the kernel include context.

## Integration Points
It is included by NVDIMM core headers and drivers that need ndctl UAPI definitions or namespace-size policy.

## Risks
Changing `ND_MIN_NAMESPACE_SIZE` affects namespace validation expectations. Since the header is intentionally thin, users needing broader NVDIMM structures must include the appropriate core headers as well.

## Test/Build Signals
Build signals are successful inclusion by NVDIMM code. Runtime behavior is indirect: namespace creation/configuration paths should reject sizes below `PAGE_SIZE` where this constant is applied.
