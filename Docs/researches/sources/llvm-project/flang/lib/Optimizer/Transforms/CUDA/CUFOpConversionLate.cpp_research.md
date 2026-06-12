# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/CUDA/CUFOpConversionLate.cpp

## Purpose
`CUFOpConversionLate.cpp` implements the late CUDA Fortran operation conversion pass for CUF dialect operations that need module-level symbol knowledge. Its active rewrite lowers `cuf.device_address` for global host symbols either to a load from a managed-memory companion pointer global or to a call to the CUDA runtime helper `CUFGetDeviceAddress`.

## Important APIs/Data Structures
- `CUFOpConversionLate` is the generated pass wrapper from `CUFOpConversionLateBase` and runs on `mlir::ModuleOp`.
- `CUFDeviceAddressOpConversion` is an `OpRewritePattern<cuf::DeviceAddressOp>` that owns a reference to a `mlir::SymbolTable`.
- `createConvertOp` inserts `fir.convert` only when the value type differs from the requested type.
- `managedPtrSuffix` is the `".managed.ptr"` suffix used to find companion globals created for non-allocatable managed globals.
- Runtime access uses `fir::runtime::getRuntimeFunc<mkRTKey(CUFGetDeviceAddress)>`, `fir::runtime::createArguments`, and source location helpers from `fir::factory`.

## Control Flow
The pass verifies that the current operation is a module, builds a symbol table, declares FIR, arithmetic, and GPU dialects legal, and applies a partial conversion containing `CUFDeviceAddressOpConversion`. The pattern extracts the root host symbol from `cuf.device_address`, looks up the corresponding `fir.global`, and first attempts the managed companion pointer path. If the companion global exists, it emits `fir.address_of`, `fir.load`, and `fir.convert`, then replaces the CUF op. Otherwise it materializes the host address, declares/gets `CUFGetDeviceAddress`, builds file and line arguments, emits a `fir.call`, converts the returned address back to the host address type, and replaces the original op.

## Dependencies
The file depends on FIR/CUF dialect ops and types, FIR codegen type conversion, CUDA runtime descriptors and allocator constants, `NameUniquer`, MLIR dialect conversion, GPU dialect legality, and Flang runtime-builder APIs. The managed-pointer lookup also depends on the naming behavior of `CUFAddConstructor` and `CompilerGeneratedNamesConversion`.

## Integration Points
This pass fits late in CUDA FIR lowering after globals and managed-memory companion globals have been created. It coordinates with `CompilerGeneratedNamesConversion` by trying both the raw companion name and the `NameUniquer::replaceSpecialSymbols` spelling. It inserts or reuses runtime declarations in the surrounding module and leaves resulting FIR calls and conversions for later lowering.

## Risks
The rewrite assumes `cuf.device_address` references a `fir.global`; non-global host symbols fail to match and remain for other handling. Companion pointer lookup is name-based, so changes to managed global naming must stay synchronized. The runtime-call path relies on source file/line argument construction and on the runtime function type matching the generated conversions. Replacement with `addr.getDefiningOp()` is tied to the conversion result being defined by an operation.

## Test/Build Signals
Useful signals are MLIR pass tests that contain `cuf.device_address` for a managed global with a companion pointer, the same case after compiler-generated name conversion, and a fallback global that emits a `CUFGetDeviceAddress` call. Build coverage should include CUDA transform registration and dialect conversion legality so `applyPartialConversion` succeeds without leaving illegal CUF ops.
