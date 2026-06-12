# Research: sources/llvm-project/compiler-rt/include/fuzzer/FuzzedDataProvider.h

## Purpose
This header provides the C++ `FuzzedDataProvider` utility used by libFuzzer targets to turn raw fuzz input bytes into typed values, strings, vectors, enums, and bounded ranges in a deterministic way.

## Important APIs/Data Structures
The central class is `FuzzedDataProvider`, constructed from a byte pointer and size. Public methods include `ConsumeBytes`, `ConsumeBytesWithTerminator`, `ConsumeRemainingBytes`, `ConsumeBytesAsString`, `ConsumeRandomLengthString`, `ConsumeRemainingBytesAsString`, `ConsumeIntegral`, `ConsumeIntegralInRange`, `ConsumeFloatingPoint`, `ConsumeFloatingPointInRange`, `ConsumeProbability`, `ConsumeBool`, `ConsumeEnum`, `PickValueInArray`, `ConsumeData`, `remaining_bytes`, and `Advance`. Internal state is `data_ptr_` and `remaining_bytes_`.

## Control Flow
The class consumes bytes from the end for numeric primitives and from the beginning for byte/string data, preserving stability when callers add new value consumers. Range helpers reduce consumed integers into caller-provided ranges, floating-point helpers map consumed integers to finite values, and string helpers stop at terminators or length bounds.

## Dependencies
It uses C++ standard library headers such as `<algorithm>`, `<array>`, `<climits>`, `<cstddef>`, `<cstdint>`, `<cstring>`, `<initializer_list>`, `<limits>`, `<string>`, `<type_traits>`, and `<vector>`. It is header-only and independent of libFuzzer runtime linkage.

## Integration Points
Fuzzer targets include this header directly to parse `LLVMFuzzerTestOneInput` data. `include/CMakeLists.txt` installs it when sanitizer/fuzzer headers are enabled.

## Risks
Consumers must handle exhaustion gracefully because reads shrink the remaining buffer. Range APIs require valid min/max arguments. Deterministic consumption order is part of the API contract, so changing front-versus-back consumption can alter fuzz corpus behavior.

## Test/Build Signals
Build signals are normal C++ compilation of fuzz targets including this header. Behavioral validation usually comes from unit tests or fuzz targets verifying stable generated values from known byte sequences.
