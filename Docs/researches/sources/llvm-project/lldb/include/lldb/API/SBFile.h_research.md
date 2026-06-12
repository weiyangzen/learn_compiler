# Research: sources/llvm-project/lldb/include/lldb/API/SBFile.h

## Purpose
`SBFile` is LLDB's public file abstraction for API methods that need input/output streams without exposing internal file classes directly. It bridges C `FILE *`, file descriptors, LLVM file objects, and LLDB `FileSP` handles.

## Important APIs/Data Structures
Constructors accept `FILE *`, `int fd`, `FileSP`, and `std::shared_ptr<llvm::raw_ostream>`. Operations include `Read`, `Write`, `Flush`, `Close`, `IsValid`, `operator bool`, `operator!`, and `GetFile`. The private member is `lldb::FileSP m_opaque_sp`.

## Control Flow
Clients wrap an existing file-like resource, pass it to SB APIs such as print/description methods, and optionally perform direct reads/writes. Ownership behavior is encoded by constructor arguments such as transfer ownership flags.

## Dependencies
Includes `SBDefines.h` and `<cstdio>`, while relying on LLDB file shared pointer typedefs and LLVM raw output streams declared elsewhere.

## Integration Points
Used by instruction, instruction list, stream redirection, and other APIs that print to an SB-managed file object.

## Risks
The most important risk is ownership confusion: wrapping borrowed descriptors or `FILE *` values incorrectly can close resources unexpectedly or leak them. Mixed C/LLVM/LLDB stream paths must agree on flush and validity semantics.

## Test/Build Signals
Tests should cover wrapping borrowed and owned descriptors, write/read counts, flush/close behavior, invalid handles, and use as a print sink from other SB APIs.
