# Research: sources/llvm-project/libc/config/app.h

**Purpose:** Selects the platform-specific application-environment header for LLVM libc.

**Important APIs/Data Structures:** This wrapper declares no types directly. It includes `src/__support/macros/properties/architectures.h`, `gpu/app.h`, `linux/app.h`, `uefi/app.h` and conditionally forwards to `gpu/app.h`, `linux/app.h`, or `uefi/app.h` based on target macros.

**Control Flow:** The preprocessor includes architecture property macros first, then chooses the platform header: GPU when `LIBC_TARGET_ARCH_IS_GPU` is defined, Linux when `__linux__` is defined, and UEFI when `__UEFI__` is defined.

**Dependencies:** Depends on `src/__support/macros/properties/architectures.h` to classify GPU targets and on the presence of platform app headers for enabled platforms.

**Integration Points:** libc support code can include this single header to access platform application-environment declarations without hard-coding the platform path.

**Risks:** The selection order matters: GPU wins before host OS macros. Unsupported platforms receive no additional declarations, so consumers must tolerate the absence of platform app data.

**Test/Build Signals:** Compilation of targets that include `config/app.h` across GPU, Linux, and UEFI configurations validates macro selection and include availability.
