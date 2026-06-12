# Research: sources/llvm-project/lldb/unittests/ObjectFile/PECOFF/TestPECallFrameInfo.cpp

## Purpose
This unit test validates PE/COFF x86_64 unwind parsing by constructing an in-memory COFF image from YAML and checking the `UnwindPlan` rows produced from Windows exception data. It covers normal prolog unwind codes, chained unwind info, and a frame-register based unwind plan.

## Important APIs and Data Structures
Key APIs are `TestFile::fromYaml`, `Module`, `ObjectFile::CreateCallFrameInfo`, `CallFrameInfo::GetUnwindPlan`, `SectionList`, `Address`, and `UnwindPlan::Row`. The fixture uses `SubsystemRAII<FileSystem, ObjectFilePECOFF>` so the PECOFF object plugin and file system are initialized for each test.

## Control Flow
`GetUnwindPlan` builds a synthetic COFF object with `.text`, `.rdata`, and `.pdata` sections, creates a module from its `ModuleSpec`, asks the object file for call frame info, and returns an unwind plan for a supplied file address. The tests then construct expected `UnwindPlan::Row` values and compare each generated row.

## Dependencies
The file depends on LLDB PECOFF object support, x86 register enum constants, testing support for YAML-backed object files, LLVM `Expected`, and GoogleTest.

## Integration Points
The tests directly exercise PECOFF call frame integration with LLDB module/object loading, section lookup, runtime function table parsing, and register-location modeling.

## Risks
The embedded YAML encodes binary unwind bytes by hand, so small byte changes can invalidate many expected row offsets. The test is architecture-specific and assumes x86_64 Windows unwind semantics.

## Test/Build Signals
Built as part of the PECOFF object-file unit tests. Passing signals correct row counts, CFA transitions, saved nonvolatile register locations, chained unwind inheritance, and frame-register CFA handling.
