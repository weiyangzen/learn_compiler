# Research: sources/llvm-project/llvm/lib/HTTP/CMakeLists.txt

Source group: `group-006342-a98abfa2a7d5`
Grouped report: `Docs/researches/groups/group-006342-a98abfa2a7d5_research.md`

## `sources/llvm-project/llvm/lib/HTTP/CMakeLists.txt`
- Purpose: builds the `LLVMHTTP` library with optional backend selection based on platform and feature flags.
- Important configuration:
  - `LLVM_ENABLE_CURL` adds `CURL::libcurl`.
  - `LLVM_ENABLE_HTTPLIB` adds `httplib::httplib`.
  - `WIN32` adds `winhttp.lib` and `crypt32.lib`.
  - `add_llvm_library(LLVMHTTP ...)` is explicitly not a component library so the LLVM dylib does not inherit curl linkage.
- Dependencies: source files are `HTTPClient.cpp`, `HTTPServer.cpp`, `StreamedHTTPResponseHandler.cpp`; `Support` is the only LLVM link component.
- Integration role: chooses transport/server backend composition at build time and preserves optionality of external HTTP dependencies.
- Risks: build-time feature matrix materially changes runtime availability and codepaths; consumers must not assume client/server support exists on all platforms/configs.
- Study notes: the comment about not using a component library is important for ABI/dependency surface management.
