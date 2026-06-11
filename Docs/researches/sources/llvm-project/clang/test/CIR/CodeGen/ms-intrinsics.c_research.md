# Research: sources/llvm-project/clang/test/CIR/CodeGen/ms-intrinsics.c

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/ms-intrinsics.c`
- Purpose: validates a small set of Microsoft intrinsics that expose return-address information.
- Important symbols/configuration: `_ReturnAddress` becomes `cir.return_address(0)` / `llvm.returnaddress.p0`; `_AddressOfReturnAddress` becomes `cir.address_of_return_address` plus bitcast / `llvm.addressofreturnaddress.p0`.
- Dependencies/integration: gated by freestanding/MS compatibility setup and, for `_AddressOfReturnAddress`, by target architecture macros.
- Risks/study notes: these are ABI- and backend-sensitive intrinsics; the important part is direct intrinsic lowering rather than any surrounding control flow.
