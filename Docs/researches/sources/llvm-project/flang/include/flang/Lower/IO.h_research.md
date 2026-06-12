# Research: sources/llvm-project/flang/include/flang/Lower/IO.h

## Purpose
`IO.h` declares lowering entry points for Fortran I/O statements into runtime calls and FIR/MLIR operations.

## Important APIs/Data Structures
- `genBackspaceStatement`, `genCloseStatement`, `genEndfileStatement`, `genFlushStatement`, `genInquireStatement`, `genReadStatement`, `genOpenStatement`, `genRewindStatement`, `genWaitStatement`, and `genWriteStatement` return an `mlir::Value` IOSTAT code.
- `genPrintStatement` lowers `PRINT` and returns no status value.
- All functions take `AbstractConverter` plus the corresponding parser statement node.

## Control Flow
The header contains declarations only. Implementations are expected to inspect parser I/O control lists, generate runtime call sequences, and return the resulting IOSTAT where the statement form supports it.

## Dependencies
Only parser statement forward declarations, `mlir::Value`, and `AbstractConverter` are required here.

## Integration Points
The lowering bridge dispatches PFT action statements to these functions when encountering I/O statements. Implementations integrate with the Fortran runtime I/O API and use `AbstractConverter` for source locations, expression lowering, and builder access.

## Risks
I/O lowering has many semantic cases, but this header’s main risk is API drift: parser node names, converter signatures, or runtime status conventions changing without updating callers.

## Test/Build Signals
Build coverage catches signature mismatches. Runtime/lowering tests should cover each I/O statement family, IOSTAT propagation, error/end/eor labels, asynchronous wait, formatted/unformatted I/O, and `PRINT`.
