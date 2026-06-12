# Research: sources/llvm-project/libc/config/gpu/app.h

**Purpose:** Declares the GPU application-environment object shared by GPU libc code.

**Important APIs/Data Structures:** Includes `hdr/stdint_proxy.h`, `src/__support/macros/config.h`, `src/__support/macros/properties/architectures.h`. Inside `LIBC_NAMESPACE_DECL`, it defines `struct DataEnvironment` with `uintptr_t *env_ptr` and declares `extern DataEnvironment app`.

**Control Flow:** There is no runtime control flow in the header. It establishes declarations that GPU runtime code can define and access.

**Dependencies:** Depends on `hdr/stdint_proxy.h` for `uintptr_t`, libc namespace/config macros, and architecture property macros.

**Integration Points:** Selected by `config/app.h` for GPU targets. GPU libc implementation code can use `app.env_ptr` to access environment data exported or initialized by the GPU runtime side.

**Risks:** The `extern` declaration requires exactly one matching definition elsewhere. ABI layout is minimal but must stay stable for host/device coordination, especially pointer-size assumptions.

**Test/Build Signals:** GPU target compilation validates includes and namespace macros. Link errors for `app` or device/host environment tests would indicate missing integration.
