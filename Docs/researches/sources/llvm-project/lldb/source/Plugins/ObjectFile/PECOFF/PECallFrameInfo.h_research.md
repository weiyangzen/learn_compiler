# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/PECOFF/PECallFrameInfo.h

## Purpose
This header declares the PE/COFF call-frame-info adapter used to expose Windows x64 exception-table unwind metadata through LLDB's generic `CallFrameInfo` interface.

## Important APIs and Data Structures
`PECallFrameInfo` derives virtually from `lldb_private::CallFrameInfo`. It declares a constructor taking `ObjectFilePECOFF`, exception-directory RVA, and size; overrides `GetAddressRange`; provides single-address and range-based `GetUnwindPlan`; and has a private `FindRuntimeFunctionIntersectsWithRange` helper. State consists of an `ObjectFilePECOFF` reference and a `DataExtractor` containing exception-directory data.

## Control flow
`ObjectFilePECOFF` creates this object when PE exception-table metadata is available. Callers ask for the address range or unwind plan for an address; the implementation searches runtime functions and decodes unwind data from the object file.

## Dependencies
The header depends on LLDB `AddressRange`, `CallFrameInfo`, `UnwindPlan`, `DataExtractor`, and forward declarations for `ObjectFilePECOFF` and LLVM `Win64EH::RuntimeFunction`.

## Integration points
This class is the bridge between PE/COFF exception-directory data and LLDB's unwinder. It is tightly coupled to `ObjectFilePECOFF` for RVA conversion and image data reads.

## Risks
The stored object-file reference must outlive the call-frame-info object. The interface advertises range-based unwind plans, but the implementation supports only a single continuous range. Non-AMD64 PE unwind formats are not represented here.

## Test/Build Signals
Compile-time signals are successful inheritance from `CallFrameInfo` and forward-declared type use. Runtime signals include `ObjectFilePECOFF::CreateCallFrameInfo` returning this object and LLDB obtaining valid unwind rows for addresses covered by `.pdata`/exception-table records.
