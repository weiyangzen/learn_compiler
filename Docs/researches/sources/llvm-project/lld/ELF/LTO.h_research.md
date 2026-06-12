# Research: sources/llvm-project/lld/ELF/LTO.h

## Purpose
`LTO.h` declares `BitcodeCompiler`, the ELF linker's adapter from parsed LLVM bitcode inputs to native relocatable object inputs. It is the public interface used by the ELF driver/link pipeline to add `BitcodeFile` objects, run LLVM LTO/ThinLTO/DTLTO code generation, and receive ordinary `InputFile` objects for the rest of linking.

## Important APIs/Data Structures
- `BitcodeCompiler(Ctx &)` configures the LLVM LTO engine from linker context.
- `add(BitcodeFile &f)` submits one bitcode file and its symbol-resolution decisions.
- `compile()` runs LTO and returns compiled native object files as `SmallVector<std::unique_ptr<InputFile>, 0>`.
- `setBitcodeLibFuncs(ArrayRef<StringRef>)` forwards known library function names to LLVM LTO.
- Internal members include `std::unique_ptr<llvm::lto::LTO> ltoObj`, native-object buffers, externally supplied `MemoryBuffer`s, output filenames, `usedStartStop` section names, ThinLTO index file stream, and a set of pending ThinLTO index names.

## Control Flow
The linker creates one compiler, calls `add` for each `BitcodeFile`, then calls `compile`. The compiler owns output buffers for each LTO task and may receive buffers from a cache or external distributed backend. Successful compile output is wrapped into ELF object `InputFile` instances, allowing subsequent linker phases to treat generated code as normal relocatable objects.

## Dependencies
The header depends on lld common LLVM aliases, LLVM dense sets, small strings, raw streams, memory buffers, and `llvm::lto::LTO`. It forward-declares `Ctx`, `BitcodeFile`, and `InputFile` to avoid exposing implementation details.

## Integration Points
`BitcodeFile` comes from `InputFiles.h`; generated objects are created through the normal ELF object factory. Symbol table state determines LTO symbol resolution, visibility, interposition, and internalization. ThinLTO index generation interacts with linker output paths and distributed build workflows.

## Risks
The interface hides many lifetime-sensitive buffers: returned object files reference memory owned by the compiler's buffers/files, so compile results must not outlive required backing storage. Resolution decisions in `add` are semantically critical for symbol visibility, wrapping, and interposition. ThinLTO index-only mode returns no object files by design, so callers must handle that control path.

## Test/Build Signals
Signals include full LTO and ThinLTO ELF tests, distributed ThinLTO index-only tests, cache tests, `--lto-obj-path`, `--emit-llvm`, symbol wrapping with LTO, `__start_/__stop_` retention with bitcode, and builds with LLVM LTO headers enabled.
