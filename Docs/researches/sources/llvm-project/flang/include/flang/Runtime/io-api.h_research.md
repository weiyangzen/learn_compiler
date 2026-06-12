# Research: sources/llvm-project/flang/include/flang/Runtime/io-api.h

## Purpose
Defines the public lowering ABI for Fortran I/O statements. It models I/O as a cookie-based statement lifecycle with begin calls, handler enabling, specifier setters, data transfer calls, inquiry helpers, and a required end call.

## Important APIs/Data Structures
- `IoStatementState` and `Cookie = IoStatementState *`.
- Unit and async aliases: `ExternalUnit`, `AsynchronousId`, `DefaultOutputUnit`, `DefaultInputUnit`.
- `InquiryKeywordHash` and constexpr `HashInquiryKeyword`.
- Begin APIs for internal/external list, formatted, unformatted, wait, close, flush, positioning, open, and inquire statements.
- Control/specifier APIs such as `EnableHandlers`, `SetAdvance`, `SetAsynchronous`, `SetAccess`, `SetAction`, `SetFile`, `SetRecl`, and `SetStatus`.
- Data transfer APIs for descriptors and scalar integer/real/complex/character/logical values, plus namelist and defined derived-type I/O.
- Completion/query APIs: `GetNewUnit`, `GetSize`, `GetIoLength`, `GetIoMsg`, `GetAsynchronousId`, `Inquire*`, and `EndIoStatement`.

## Control Flow
Lowering begins an I/O statement and receives a cookie. It optionally enables caller-handled conditions, applies control or connection specifiers, performs data item transfers, queries statement outputs, and must call `EndIoStatement`. After an error/end condition that is being handled, transfer calls return false and later items should be skipped.

## Dependencies
Includes `uint128.h`, `entry-names.h`, `iostat-consts.h`, `magic-numbers.h`, `<cinttypes>`, and `<cstddef>`. It forward-declares `Descriptor`, `NamelistGroup`, `NonTbpDefinedIoTable`, and `IoStatementState`.

## Integration Points
This is the central interface between lowering and runtime I/O implementation for `READ`, `WRITE`, `PRINT`, `OPEN`, `CLOSE`, `INQUIRE`, `WAIT`, `BACKSPACE`, `ENDFILE`, `REWIND`, `FLUSH`, namelist, defined I/O, and internal I/O. It integrates with IOSTAT constants, default unit constants, descriptor-based data transfer, and asynchronous I/O IDs.

## Risks
The cookie lifecycle is strict: using a cookie after `EndIoStatement` is invalid. Handler flags must match statement specifiers to avoid unwanted termination or missed branches. Specifier keyword strings are constrained to expected values. Internal I/O scratch area sizing, descriptor copies, unit-number overflow, and asynchronous state are subtle.

## Test/Build Signals
Tests should cover every Begin/End family, handler combinations for `IOSTAT=`, `ERR=`, `END=`, and `EOR=`, scalar and descriptor transfers, namelist, defined I/O, internal array/scalar I/O, open specifiers, inquire keyword hashes, `NEWUNIT=`, asynchronous IDs, and unit-number range checks.
