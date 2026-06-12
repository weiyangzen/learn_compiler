# Research: sources/gcc/libstdc++-v3/config/io/basic_file_stdio.h

## Purpose
Declares the `std::__basic_file<char>` specialization that wraps the underlying C `FILE*`/descriptor layer used by libstdc++ file streams.

## Important APIs/Data Structures
Defines data members `_M_cfile` and `_M_cfile_created`, constructors including a move constructor, `open`/`sys_open`/`close`, state accessors `is_open`, `fd`, `file`, buffered I/O methods `xsputn`, `xsputn_2`, `xsgetn`, position/sync methods `seekoff`, `sync`, `showmanyc`, and C++11 `native_handle_type`/`native_handle()`.

## Control Flow
This header provides the class interface only. Ownership is tracked with `_M_cfile_created`: if the wrapper opened the C file itself it must close it, otherwise `sys_open(__c_file*)` can attach without ownership. Conditional compilation tailors the native handle type to pure stdio, Windows OS handles, or POSIX descriptors.

## Dependencies
Depends on `<bits/c++io.h>` for `__c_lock` and `__c_file`, `<ios>` for stream types, and `<bits/move.h>` for `swap`.

## Integration Points
Used by libstdc++ `basic_filebuf` and related iostream internals as the portability layer between standard streams and libc/OS file APIs.

## Risks
This class is a lifetime boundary around raw file handles. Any mismatch between `_M_cfile_created` and actual ownership would leak or double-close resources. ABI layout also matters because it is used internally across multiple stream components.

## Test/Build Signals
Build signal: always relevant for stdio-backed file stream configurations. Test signal: iostream/filebuf open-close, seeking, and native-handle tests are the downstream validation points.
