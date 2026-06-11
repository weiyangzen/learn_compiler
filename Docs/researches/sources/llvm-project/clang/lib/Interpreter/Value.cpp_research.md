# Research: sources/llvm-project/clang/lib/Interpreter/Value.cpp

Source group: `group-004945-7cf63b13829a`
Grouped report: `Docs/researches/groups/group-004945-7cf63b13829a_research.md`

## `sources/llvm-project/clang/lib/Interpreter/Value.cpp`
- Purpose: implements `clang::Value`, the interpreter-side boxed value object for scalars, pointers, records, arrays, and temporaries.
- Important symbols/configuration: internal `ValueStorage` allocates payload plus metadata/refcount/destructor pointer and uses an 8-byte canary to detect untouched storage; `ConvertQualTypeToKind` maps AST types to `Value::Kind`; manual allocation is enabled for records, constant arrays, and member pointers that may need destructor handling.
- Dependencies/integration: depends on `Interpreter::CompileDtorCall` to lazily obtain destructor entry points for C++ records; printing delegates back to interpreter methods `ValueTypeToString` and `ValueDataToString`.
- Risks/study notes: visible move-constructor logic calls `Release()` on moved storage, which looks inconsistent with normal move ownership transfer and is worth close review; array destructor support multiplies nested constant-array extents into `ElementsSize`; `IsAlive()` treats “payload differs from canary” as constructed/live.
