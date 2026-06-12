# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ModuleDependencyCollector.h

## Purpose
This header defines `ModuleDependencyCollectorAdaptor`, an LLDB adaptor around Clang's `ModuleDependencyCollector`. Its purpose is to forward module dependency file discoveries into an LLVM `FileCollectorBase` while avoiding Clang's normal destination mapping and file-map output behavior.

## Important APIs/data structures
`ModuleDependencyCollectorAdaptor` derives from `clang::ModuleDependencyCollector`. Its constructor accepts a `std::shared_ptr<llvm::FileCollectorBase>`. It overrides `addFile`, `insertSeen`, `addFileMapping`, and `writeFileMap`. The only stored data member is `m_file_collector`, the optional forwarding target.

## Control flow
Construction initializes the base `ModuleDependencyCollector` with an empty destination directory and the real VFS. When Clang reports a file via `addFile`, the adaptor checks whether `m_file_collector` is present and calls `addFile(Filename)` on it. `insertSeen` always returns false, meaning the adaptor does not suppress repeated files through the base collector's seen set. `addFileMapping` and `writeFileMap` are no-ops.

## Dependencies
The header depends on `clang/Frontend/Utils.h` for `ModuleDependencyCollector`, `llvm/Support/FileCollector.h` for `FileCollectorBase`, `llvm/ADT/StringRef.h`, and LLVM's real filesystem VFS helper used in the constructor initializer.

## Integration points
This adaptor sits between Clang module dependency discovery and LLDB/LLVM file collection. It is useful where LLDB needs to collect source/module-related files for expression evaluation or reproducers without asking Clang's dependency collector to copy files or emit a file map itself.

## Risks
Returning false from `insertSeen` can allow duplicate `addFile` calls; the downstream collector must tolerate that. Ignoring `FileDst`, file mappings, and file-map writing is intentional but means this adaptor is unsuitable for workflows needing Clang's original remapping output. A null `m_file_collector` silently drops dependencies.

## Test/build signals
Build coverage comes from compiling against Clang frontend utility APIs. Behavioral tests should verify that `addFile` reaches the provided `FileCollectorBase`, that null collectors do not crash, and that no file mappings or file-map writes are produced.
