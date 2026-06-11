# Research: sources/llvm-project/llvm/include/llvm/Support/VirtualFileSystem.h

Source group: `group-006237-26f7f8304494`
Grouped report: `Docs/researches/groups/group-006237-26f7f8304494_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/VirtualFileSystem.h`
Purpose: large abstraction layer for virtualized filesystem access, including real, overlay, proxy, in-memory, YAML-backed redirecting, and tracing filesystems. Important symbols include `Status`, `File`, directory iterators, abstract `vfs::FileSystem`, factory functions (`getRealFileSystem`, `createPhysicalFileSystem`, `getVFSFromYAML`), concrete `OverlayFileSystem`, `ProxyFileSystem`, `InMemoryFileSystem`, `RedirectingFileSystem`, `YAMLVFSWriter`, and `TracingFileSystem`. Dependencies are extensive: refcounting, RTTI, `MemoryBuffer`, filesystem/path/status APIs, `SourceMgr`, chrono, YAML-related parsing entrypoints, and many containers. Integration role: foundational I/O indirection for Clang/LLVM tooling, reproducer generation, overlays, test isolation, and syscall tracing. Risks/study notes: this header encodes many semantic contracts around path canonicalization, working directories, external-path exposure, overlay precedence, symlink depth limits, and redirect behavior; several classes are stateful and mutable, so subtle bugs often come from path normalization or mismatched virtual vs external naming.
