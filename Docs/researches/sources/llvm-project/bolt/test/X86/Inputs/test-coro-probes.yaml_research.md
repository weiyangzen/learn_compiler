# Research: sources/llvm-project/bolt/test/X86/Inputs/test-coro-probes.yaml

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_ee164335605b_0001: lines 1-2229
- chunk_0de15c972d47_0002: lines 2230-2946

## Synthesized Findings

### chunk_ee164335605b_0001 lines 1-2229

# Chunk Research: chunk_ee164335605b_0001

Source path: `sources/llvm-project/bolt/test/X86/Inputs/test-coro-probes.yaml`
Line range: 1-2229

## Scope

This chunk is the first 2,229 lines of a YAML-encoded ELF fixture used by LLVM BOLT X86 tests. It is declarative input for LLVM's YAML ELF object tooling, not executable source code. The visible object is a 64-bit little-endian x86-64 shared object (`ET_DYN`) with a populated program-header table, section table, relocations, pseudo-probe metadata, build attributes, and the first large portion of the symbol table.

The chunk fully contains the ELF header, all program headers, all visible section definitions, and the start of `Symbols:` through `data_start`. It ends at the `Name:` line for a libc++ chrono duration constructor symbol, so that final symbol entry continues in the next chunk.

## APIs And Data Defined

The primary "API" exposed by this file is the YAML schema consumed by `yaml2obj`/LLVM object readers to materialize a reproducible ELF binary for BOLT tests:

- `FileHeader` defines an x86-64 ELF DSO with entry point `0x2240`.
- `ProgramHeaders` define loadable read-only, executable, read-only data, and read-write segments, plus interpreter, dynamic, note, GNU property, EH frame, stack, and RELRO headers.
- `Sections` define standard dynamic-linking sections (`.dynsym`, `.dynstr`, `.gnu.version`, `.gnu.version_r`, `.rela.dyn`, `.rela.plt`, `.dynamic`, `.got`, `.got.plt`), executable payload sections (`.init`, `.plt`, `.text`, `.fini`), read-only/unwind/exception sections (`.rodata`, `.eh_frame_hdr`, `.eh_frame`, `.gcc_except_table`), writable runtime sections (`.init_array`, `.fini_array`, `.data.rel.ro`, `.data`, `.bss`), metadata sections (`.comment`, `.annobin.notes`, `.gnu.build.attributes`), and BOLT-relevant probe sections (`.pseudo_probe_desc`, `.pseudo_probe`).
- `.pseudo_probe` has `SHF_LINK_ORDER` and links to `.text`, making it dependent on text layout. `.pseudo_probe_desc` carries a large descriptor blob with function/probe naming metadata.
- `.rela.dyn` and `.rela.plt` encode relocation contracts for C++ ABI data, GOT entries, PLT calls, `__gxx_personality_v0`, libc/libc++ functions, and vtables/typeinfo.
- `Symbols:` begins with section symbols, file symbols (`Scrt1.o`, `test_coro.cpp`, `crtstuff.c`), coroutine clone symbols for `foo1()` and `foo2()`, GCC exception-table labels, CRT helpers, libc++ container/chrono/function helpers, BOLT-relevant coroutine support symbols, and runtime objects such as `_GLOBAL_OFFSET_TABLE_`, `_DYNAMIC`, and `data_start`.

Important user-level function symbols visible in this chunk include `foo1()` clone entries (`resume`, `cleanup`, `destroy`, and await-suspend wrappers), `foo2()` clone entries, `Task::promise_type` methods, `co_sleep` awaiter methods, `task_queue` references implied by symbols just outside this chunk, and many libc++ support routines for `std::__1::queue`, `std::__1::deque`, `std::__1::function<bool()>`, `std::__1::chrono`, and ostream/string handling.

## Control Flow

The YAML itself has no runtime control flow. The encoded ELF does, through `.text` and symbol metadata:

1. Dynamic loader setup is modeled by `.interp`, `.dynamic`, `.got`, `.got.plt`, versioning, and relocation sections.
2. Process entry goes through `_start`/`__libc_start_main` according to the dynamic symbols and relocation records; the chunk's header entry point is `0x2240`.
3. Static initialization is represented by `.init`, `.init_array`, `_GLOBAL__sub_I_test_coro.cpp`, `__cxx_global_var_init`, and C++ atexit/finalization relocations.
4. Coroutine flow is represented by the split symbols for `foo1()` and `foo2()`: normal entry symbols are outside or later in the full table, while this chunk includes resume, cleanup, destroy, and await-suspend wrapper clones. The symbol layout suggests BOLT must preserve/probe separate coroutine-generated code regions rather than treat each source function as a single contiguous body.
5. Await/scheduling flow is implied by `co_sleep::await_ready`, `await_suspend`, `await_resume`, a lambda call operator inside `await_suspend`, and libc++ `queue<function<bool()>>`/`deque` helpers. These encode an event/task queue style coroutine test fixture.
6. Exception and cleanup flow is modeled through `.gcc_except_table`, `.eh_frame*`, `__gxx_personality_v0`, `_Unwind_Resume`, `__cxa_begin_catch`, `__cxa_end_catch`, `__cxa_throw`, and several `bad_function_call`/`bad_array_new_length` symbols.

The actual machine-code control-flow graph is not described in YAML structure; it is packed as large hex blobs in `.text`, `.plt`, unwind, and exception sections. Symbol addresses and sizes provide the chunk-local map BOLT/test tools can use to recover function boundaries.

## State And Data Effects

This chunk declares object-file state rather than mutable program state:

- Segment and section virtual addresses establish the fixture's address model: executable code begins around `0x2000`/`.text` at `0x2200`, read-only data at `0xA000`, and writable/dynamic data near `0xEC60` onward.
- `.bss` starts at `0xF110` with size `0x38`; visible symbols include `completed.0` and later chunk references likely complete more globals. `data_start` is weak at `0xF100`.
- `.data.rel.ro` contains vtables/typeinfo and coroutine/function object metadata that are relocated through `.rela.dyn`.
- `.dynamic`, `.got`, and `.got.plt` encode runtime dynamic-linker state and PLT binding slots.
- `.pseudo_probe_desc` and `.pseudo_probe` encode profiling/probe state consumed by BOLT and pseudo-probe-aware tools. The link-order dependency from `.pseudo_probe` to `.text` is central for correlating probes with function addresses.
- The symbol table records state needed by BOLT for disassembly, function discovery, clone naming, exception labels, weak/hidden libc++ template functions, and external runtime calls.

No local variables, heap state, or source-level C++ data structures are directly visible. Those are inferred from mangled symbol names and binary metadata.

## Dependencies

Direct format dependencies:

- LLVM YAML ELF schema as accepted by `yaml2obj` and consumed by LLVM/BOLT test infrastructure.
- ELF64/x86-64 semantics for program headers, section flags, relocation types, symbol binding/type, GNU versioning, GNU build attributes, and link-order sections.
- BOLT pseudo-probe support for `.pseudo_probe_desc` and `.pseudo_probe`, including the `.pseudo_probe` to `.text` link.

Runtime/object dependencies encoded by the fixture:

- glibc versions `GLIBC_2.34` and `GLIBC_2.2.5` through `.gnu.version_r`.
- C++ ABI and exception runtime symbols such as `__gxx_personality_v0`, `__cxa_*`, `_Unwind_Resume`, typeinfo, and vtables.
- libc/libc++ symbols for allocation/deallocation, `std::__1::cout`, ostream operations, locale/ctype, strings, `std::function`, `std::queue`, `std::deque`, coroutine handles, `std::chrono`, `sleep_for`, `memset`, `memmove`, and `strlen`.
- The source-level fixture appears to have been compiled from `test_coro.cpp` plus startup/CRT objects, but this chunk contains only the generated ELF YAML, not the original C++ source.

## Risks And Invariants

- Hex payload fidelity is critical. `.text`, `.eh_frame`, `.gcc_except_table`, `.pseudo_probe_desc`, and `.pseudo_probe` are large opaque byte strings; a one-byte change can invalidate disassembly, unwind info, probe correlation, or relocation expectations.
- Address consistency is an invariant across headers, sections, relocations, and symbols. BOLT tests can fail if a symbol value, section address, relocation addend, or program-header range drifts independently.
- `.pseudo_probe` must remain linked to `.text`; losing `SHF_LINK_ORDER` or the `Link: .text` association would undermine the probe-to-code relationship the test likely targets.
- Coroutine clone names are semantically important. BOLT's handling of coroutine probes depends on distinguishing `foo1()`/`foo2()` resume, cleanup, destroy, and await-suspend wrapper fragments.
- Dynamic relocation entries tie `.data.rel.ro`, GOT slots, vtables, typeinfo, and C++ runtime references together. Manual edits can produce a YAML file that still parses but materializes an inconsistent ELF.
- The line range ends in the middle of a symbol entry. Any chunk-local interpretation of the final `Name:` at line 2229 is incomplete until the next chunk supplies `Type`, `Section`, `Binding`, `Value`, and `Size`.
- Many symbols are weak/template-instantiated libc++ helpers. Their long mangled names are part of the fixture's binary identity; shortening, demangling in-place, or normalizing ABI tags would change the test input.

## Unresolved Cross-Chunk References

- The symbol entry beginning at line 2229 (`std::__1::chrono::duration<long long, ratio<1,1000000000>>::duration...`) continues at lines 2230-2234 outside this chunk.
- Later lines contain additional important symbols absent from this chunk's range, including `DW.ref.__gxx_personality_v0`, `_start`, `co_sleep::await_suspend`, `task_queue`, full `foo1()`/`foo2()` entry symbols, `main`, `_init`, `_fini`, and `DynamicSymbols:`.
- The full test driver that consumes this YAML is outside the chunk; the exact BOLT invocation and FileCheck expectations must be resolved from surrounding test files.
- The original `test_coro.cpp` source is only referenced by symbol metadata here. Source-level coroutine intent, expected probe IDs, and scheduling behavior must be inferred from other chunks or companion test files.
- Because `.text` and pseudo-probe data are opaque hex in this chunk, precise CFG/probe mapping requires decoding the generated ELF or consulting BOLT test expectations outside this chunk.


### chunk_0de15c972d47_0002 lines 2230-2946

# Chunk Research: chunk_0de15c972d47_0002

Source path: `sources/llvm-project/bolt/test/X86/Inputs/test-coro-probes.yaml`  
Line range: 2230-2946

## Scope

This chunk is the tail of an LLVM YAML object description for a BOLT X86 coroutine-probe test input. The visible content is metadata, not executable source: it finishes the static `Symbols:` array, defines the `DynamicSymbols:` array, and terminates the YAML document with `...`. The chunk therefore exposes the object-file API surface that `yaml2obj` or equivalent LLVM test tooling will materialize, especially symbol names, ELF types, bindings, sections, values, sizes, visibility, and dynamic imports.

## APIs And Symbol Surface

The chunk describes two symbol APIs:

- Static ELF symbol table entries, continuing from a previous chunk at line 2230 and running through `main`, `_init`, and the start of `DynamicSymbols:` at line 2813.
- Dynamic symbol entries from lines 2814-2945, listing runtime imports and externally resolved C++ ABI/libc/libc++ names.

Visible globally bound test/program entry points and state include:

- `_start` at `.text` address `0x2240`, size `0x26`, global function.
- `_Z4foo1v` at `.text` address `0x2330`, size `0x3EF`, global function.
- `_Z4foo2v` at `.text` address `0x2810`, size `0x3EF`, global function.
- `main` at `.text` address `0x2CF0`, size `0xDD`, global function.
- `_init` at `.init` address `0x2000` and `_fini` at `.fini` address `0x92B0`.
- `task_queue`, a global `.bss` object at `0xF118`, size `0x30`.
- ELF data markers `__data_start`, `__TMC_END__`, `__bss_start`, `_edata`, and `_end`.

Visible coroutine/task support symbols include weak libc++/user-code functions:

- `Task::promise_type` methods: `get_return_object`, `initial_suspend`, `final_suspend`, and `unhandled_exception`.
- `co_sleep` methods: constructor, `await_ready`, `await_suspend`, `await_resume`, and the lambda created inside `await_suspend`.
- `std::__1::coroutine_handle<void>` and `std::__1::coroutine_handle<Task::promise_type>` constructors.
- Several `std::__1::function<bool()>`, `std::__1::queue`, `std::__1::deque`, allocator, split-buffer, pair, chrono-duration, and move/move-backward helper instantiations.

Visible RTTI/vtable/typeinfo object symbols include:

- `DW.ref.__gxx_personality_v0`, hidden weak `.data` object.
- `std::__1::__function::__base<bool()>` vtable, RTTI, and type-name symbols.
- The lambda type name and RTTI for `co_sleep::await_suspend(...)::{lambda()#1}`.
- The concrete `std::__1::__function::__func<lambda, bool()>` vtable, RTTI, destructor, clone, `target`, `target_type`, call, and destroy/deallocate helpers.
- Dynamic references to `std::bad_array_new_length`, `std::__1::bad_function_call`, `std::exception`, and C++ ABI class-type-info vtables.

The dynamic import surface includes C/libc/C++ runtime functions and objects: `memset`, `memmove`, `strlen`, `__libc_start_main`, `__cxa_*` exception/atexit/finalization APIs, `__gxx_personality_v0`, `_Unwind_Resume`, allocation/deallocation operators, `std::__1::cout`, `std::__1::this_thread::sleep_for`, `std::__1::chrono::steady_clock::now`, ostream operations, locale/facet APIs, and transaction-memory clone-table hooks.

## Control Flow

No YAML control flow exists inside this chunk, but the symbol layout describes the executable control-flow surface expected by the test object:

- Process startup enters `_start`, which depends on dynamic `__libc_start_main` and eventually reaches `main`.
- `main` is the visible top-level user function, likely calling `foo1` and `foo2` or otherwise exercising coroutine execution; the implementation bodies are outside this YAML metadata chunk.
- `_Z4foo1v` and `_Z4foo2v` are global functions with equal sizes and adjacent coroutine-test roles. Their address separation and sizes are likely meaningful to BOLT probe placement or profile correlation.
- Coroutine suspension uses `co_sleep::await_ready`, `await_suspend`, `await_resume`, `Task::promise_type` methods, coroutine-handle construction, chrono conversion helpers, steady-clock access, and `std::this_thread::sleep_for`.
- `co_sleep::await_suspend` has an associated lambda and `std::function<bool()>` wrapper surface. The lambda callable, clone, target, type, destroy, and vtable entries imply a delayed callback stored through standard-library function/deque/queue machinery.
- Exception-control paths are represented by `__cxa_begin_catch`, `__cxa_end_catch`, `__cxa_throw`, `__cxa_allocate_exception`, `_Unwind_Resume`, `__gxx_personality_v0`, and `std::terminate`.

Because only symbols are visible, call edges, basic blocks, relocations, and probe annotations must be recovered from earlier YAML sections or from the generated object, not from this chunk alone.

## State And Data Model

The chunk declares object-file state rather than mutable source-level variables:

- `.text`, `.init`, and `.fini` addresses and sizes give BOLT a stable function layout for test execution.
- `.bss` carries `task_queue` and end markers; `task_queue` is the only visible named mutable user-level global in this range.
- `.data`, `.data.rel.ro`, and `.rodata` carry ABI/runtime metadata such as typeinfo, vtables, type-name strings, `__dso_handle`, `DW.ref.__gxx_personality_v0`, and ELF data markers.
- Weak binding is heavily used for inline/template/libc++ instantiations, allowing duplicate COMDAT-like definitions to co-exist with link/runtime resolution.
- Hidden visibility is applied to selected ABI support symbols and local libc++ implementation methods, preserving their presence in the symbol table while constraining dynamic visibility.
- Dynamic symbols omit concrete sections/addresses because they are resolved externally at runtime, while static symbols in this chunk often specify section, value, size, and sometimes hidden visibility.

## Dependencies

The chunk depends on LLVM YAML object semantics and ELF naming rules. The generated object relies on:

- ELF symbol fields: `Name`, `Type`, `Section`, `Binding`, `Value`, `Size`, and `Other`.
- x86-64 Linux runtime conventions: `_start`, `__libc_start_main`, `_init`, `_fini`, PLT/dynamic-symbol resolution, and GLIBC versioned symbol names in the static symbol list.
- C++ exception and RTTI ABI: `__gxx_personality_v0`, `DW.ref.__gxx_personality_v0`, `_Unwind_Resume`, `__cxa_*`, `type_info`, and vtable/typeinfo objects.
- libc++ ABI and inline namespace markers, including many `std::__1` and `B8ne220000` ABI-tagged mangled names.
- Standard library facilities used by the coroutine test: `std::function<bool()>`, `std::queue`, `std::deque`, allocators, `std::chrono`, `std::this_thread::sleep_for`, `std::cout`, ostream sentry/flush/put/endl, string initialization/destruction, locale/facet handling, and allocation operators.

## Risks And Fragility

- The chunk starts in the middle of a symbol entry: line 2230 has `Type: STT_FUNC`, but the corresponding `Name` is outside the line range. A merger must preserve the previous chunk's `Name` and this chunk's fields together.
- Mangled libc++ symbols are extremely version- and configuration-sensitive. ABI tag changes, compiler upgrades, libc++ layout changes, or different coroutine lowering could invalidate exact names.
- Static symbols include GLIBC-versioned names such as `memset@GLIBC_2.2.5`, `__cxa_atexit@GLIBC_2.2.5`, `__cxa_finalize@GLIBC_2.2.5`, and `__libc_start_main@GLIBC_2.34`, while `DynamicSymbols` lists unversioned spellings. Tests depending on exact symbol spelling may be host/toolchain-sensitive unless the YAML object generation fully controls versioning.
- BOLT tests commonly depend on exact addresses, function sizes, and section placement. Any edit to prior code/section bytes can require synchronized updates to the values and sizes visible here.
- Weak and hidden visibility combinations are semantically meaningful for linker and BOLT symbol handling. Simplifying or dropping `Other: [ STV_HIDDEN ]` on these entries could change dynamic visibility or symbol matching.
- `task_queue` size/address and `__bss_start`/`_end` boundaries encode the data-layout contract. Any BSS-size drift would need coordinated updates across section headers, symbols, and possibly relocations outside this chunk.
- The `DynamicSymbols` list must stay aligned with relocation/import requirements declared earlier in the file. Missing or extra dynamic imports could make `yaml2obj` output invalid or alter relocation resolution in BOLT tests.

## Unresolved Cross-Chunk References

- The symbol whose fields occupy lines 2230-2234 has its `Name` outside this chunk, so this report cannot identify that entry without the previous chunk.
- The beginning of the `Symbols:` array, section definitions, program headers, relocations, notes, probe metadata, and YAML header are outside this range. They are required to validate whether the addresses and dynamic imports here are internally consistent.
- Function bodies and basic-block/probe layout are not present in this chunk. Control-flow conclusions are inferred from symbol names and ABI roles only.
- The source-level C++ file or earlier YAML content likely defines the relationship among `main`, `foo1`, `foo2`, `Task`, `co_sleep`, and `task_queue`; this chunk only names those compiled artifacts.
- The final per-file merged report must reconcile this tail chunk with earlier chunks to explain full object purpose, exact BOLT test expectations, and whether these symbols correspond to generated coroutine probe locations.

