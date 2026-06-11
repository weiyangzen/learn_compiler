# Research: sources/llvm-project/clang/utils/ABITest/TypeGen.py

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/utils/ABITest/TypeGen.py`
Purpose: defines the type model and generators for ABI test synthesis across builtins, enums, records, arrays/vectors, complex numbers, and function signatures.
Important symbols: type classes (`BuiltinType`, `EnumType`, `RecordType`, `ArrayType`, `ComplexType`, `FunctionType`) pair with generators (`FixedTypeGenerator`, `EnumTypeGenerator`, `ArrayTypeGenerator`, `RecordTypeGenerator`, `FunctionTypeGenerator`, `AnyTypeGenerator`).
Dependencies/integration: depends on `Enumeration.py` for tuple indexing; `ABITestGen.py` uses these objects both for emitted typedefs and generated test values.
Risks/study notes: this is old Python code with visible issues such as `is 0`, `tuple(size)`, and `false` instead of `False` in `FixedArrayTypeGenerator`; some code paths may be unused in practice, but they are hazards if expanded.
