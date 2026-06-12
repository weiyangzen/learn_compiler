# Research: sources/linux/drivers/crypto/caam/compat.h

## Purpose
This header centralizes the broad set of Linux kernel, networking, DMA, and crypto headers needed across the CAAM driver family. It does not define CAAM logic itself; it standardizes include coverage and reduces repetitive per-file include lists.

## Important APIs/Data Structures
- No CAAM-owned structs or functions are declared here.
- It pulls in common kernel primitives such as devices, interrupts, DMA, clocks, debugfs, IO access, and the Linux crypto API headers used by the various CAAM algorithm backends.

## Control Flow
There is no runtime control flow. The effect is purely at compile time: CAAM sources include `compat.h` first or near-first, then rely on the imported kernel definitions without restating them.

## Dependencies
- Kernel core headers: `kernel.h`, `module.h`, `device.h`, `interrupt.h`, `io.h`, `slab.h`, `types.h`.
- Crypto framework headers: algorithm registration, skcipher, hash, AEAD, RNG, RSA, akcipher, and helper APIs.
- Networking/IOMMU/platform headers: `xfrm.h`, `iommu.h`, `of_platform.h`, `clk.h`, `dma-mapping.h`.

## Integration Points
- Used by nearly every file in this CAAM subset.
- Serves as a lightweight compatibility umbrella for both controller/backend code and algorithm implementations.

## Risks
- Because it imports many subsystems, small changes can trigger wide recompilation and hidden include dependencies.
- The broad include surface can mask missing direct includes in individual `.c` or `.h` files, which may complicate future refactoring.

## Test/Build Signals
- The file’s value is purely build-time. Successful inclusion is indicated indirectly by successful compilation of CAAM modules.
- No tests, runtime logging, or module registration originate here.
