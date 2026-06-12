# Research: sources/llvm-project/libc/config/baremetal/aarch64/headers.txt

**Purpose:** Declares the public libc header targets installed or generated for Baremetal aarch64 builds.

**Important APIs/Data Structures:** Populates `TARGET_PUBLIC_HEADERS` with 26 header targets: `libc.include.assert`, `libc.include.complex`, `libc.include.ctype`, `libc.include.elf`, `libc.include.errno`, `libc.include.features`, `libc.include.fenv`, `libc.include.float`, `libc.include.inttypes`, `libc.include.limits`, `libc.include.locale`, `libc.include.math`, `libc.include.setjmp`, `libc.include.stdbit`, `libc.include.stdckdint`, `libc.include.stdfix`, `libc.include.stdint`, `libc.include.stdio`, `libc.include.stdlib`, `libc.include.string`....

**Control Flow:** The file is declarative CMake data. It sets the base public header list and may append optional headers under conditions such as `LLVM_LIBC_ENABLE_EXPERIMENTAL_ENTRYPOINTS`.

**Dependencies:** Each header target must be defined by `add_header`, `add_gen_header`, or related header-library rules. Optional entries depend on matching feature flags and selected entrypoints.

**Integration Points:** Header installation/generation and public include validation consume `TARGET_PUBLIC_HEADERS`. It must stay consistent with the platform entrypoint list so generated headers expose only supported APIs.

**Risks:** Listing a header without matching implementations can expose unsupported APIs, while omitting a header hides available entrypoints. Commented-out headers, such as disabled platform support, need to remain intentional.

**Test/Build Signals:** Building public header targets and compiling tests that include the listed headers validate this file. Header-generation failures or missing `libc.include.*` targets indicate list drift.
