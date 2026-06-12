# Research: sources/llvm-project/lldb/unittests/Process/gdb-remote/GDBRemoteCommunicationServerLLGSTest.cpp

## Purpose
This test validates `LLGSArgToURL`, the argument normalizer used by `lldb-server gdbserver`/LLGS to convert legacy listen/connect arguments into transport URLs.

## Important APIs/Data Structures
The only product API under test is `LLGSArgToURL(StringRef, bool reverse_connect)`. Inputs cover explicit `listen://` and `connect://` URLs, legacy `tcp://`, Unix socket URL forms, host/port pairs, bare paths, and the `:port` shorthand.

## Control Flow
One test enumerates URL conversion cases. Explicit new-style URLs pass through unchanged. Non-reverse legacy listen inputs become `listen://`, `unix-accept://`, or related accept forms. Reverse-connect host/port inputs become `connect://`, while other inputs become `unix-connect://`.

## Dependencies
The file depends on `GDBRemoteCommunicationServerLLGS.h` and GoogleTest.

## Integration Points
This normalizer is part of LLGS startup argument handling and feeds LLDB host connection URL parsing. It bridges older command-line syntax to the newer URL scheme.

## Risks
The test is string-table driven and does not open sockets, so it cannot catch connection-layer interpretation changes. Edge cases around unusual IPv6, malformed schemes, and platform-specific Unix socket support are only covered by representative strings.

## Test/Build Signals
Passing tests signal that LLGS command-line address compatibility remains stable for common listen and reverse-connect forms.
