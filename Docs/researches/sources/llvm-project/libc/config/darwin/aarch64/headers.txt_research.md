# Research: sources/llvm-project/libc/config/darwin/aarch64/headers.txt

**Purpose:** Declares the public libc header targets installed or generated for Darwin aarch64 builds.

**Important APIs/Data Structures:** Populates `TARGET_PUBLIC_HEADERS` with 13 header targets: `libc.include.ctype`, `libc.include.errno`, `libc.include.fenv`, `libc.include.float`, `libc.include.stdint`, `libc.include.inttypes`, `libc.include.limits`, `libc.include.math`, `libc.include.setjmp`, `libc.include.stdlib`, `libc.include.string`, `libc.include.strings`, `libc.include.wctype`.

**Control Flow:** The file is declarative CMake data. It sets the base public header list and may append optional headers under conditions such as none declared directly.

**Dependencies:** Each header target must be defined by `add_header`, `add_gen_header`, or related header-library rules. Optional entries depend on matching feature flags and selected entrypoints.

**Integration Points:** Header installation/generation and public include validation consume `TARGET_PUBLIC_HEADERS`. It must stay consistent with the platform entrypoint list so generated headers expose only supported APIs.

**Risks:** Listing a header without matching implementations can expose unsupported APIs, while omitting a header hides available entrypoints. Commented-out headers, such as disabled platform support, need to remain intentional.

**Test/Build Signals:** Building public header targets and compiling tests that include the listed headers validate this file. Header-generation failures or missing `libc.include.*` targets indicate list drift.
