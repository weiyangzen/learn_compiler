# Research: sources/linux/arch/parisc/kernel/perf_images.h

## Purpose
`perf_images.h` stores the prebuilt hardware programming images consumed by the legacy PA-RISC intrigue performance counter driver. Instead of trusting userspace to upload arbitrary bitstreams, the kernel keeps a curated set of known-good image payloads for supported measurement modes on PCX-U and PCX-W family processors.

## Important APIs/Data Structures
The key definitions are `PCXU_IMAGE_SIZE`, `PCXW_IMAGE_SIZE`, `onyx_images`, and `cuda_images`. Each array element is a full register-programming image laid out as `uint32_t` words, and comments above many entries describe the intended measurement mode, such as CPI, bus utilization, TLB miss behavior, branch prediction behavior, or instruction miss alignment. The arrays are marked `__ro_after_init`, reflecting that they are static configuration artifacts rather than mutable runtime state.

## Control Flow
There is no executable control flow in this header. Its effective runtime path is through `perf.c`: userspace selects an image index, `perf_write` validates the choice against the CPU interface type, and `perf_config` passes the chosen `onyx_images[test]` or `cuda_images[test]` payload into `perf_write_image`, which serializes the words into RDR and Runway state.

## Dependencies
The header depends on the legacy perf driver's understanding of exact image sizes and of which image indices are valid for each interface family. The comments imply that the payloads were derived from HP-UX or other vendor-provided sources, and their meaning only makes sense when combined with the RDR metadata and write sequencing in `perf.c` and `perf_asm.S`.

## Integration Points
`perf.c` is the sole meaningful integration point. It treats these arrays as authoritative microcode-like configurations for the processor's performance-monitor logic. The disabled `perf_patch_images` routine in `perf.c` shows that some images were historically expected to contain patched-in kernel addresses for TLB miss measurements, which further couples the raw payload format to surrounding kernel state.

## Risks
These large opaque tables are difficult to audit. A single incorrect constant can reprogram hardware incorrectly, distort counters, or in the worst case upset CPU behavior, and normal code review offers little semantic leverage over thousands of hex words. The fact that image semantics are only partially documented in comments increases the maintenance burden and makes regression detection dependent on hardware behavior rather than source readability.

## Test/Build Signals
Build signals are mostly structural: the arrays must keep sizes consistent with `PCXU_IMAGE_SIZE` and `PCXW_IMAGE_SIZE`, and `perf.c` must compile and index them correctly. Runtime signals come from successful legacy perf sessions on supported CPUs, especially when choosing multiple documented image modes and observing expected counter behavior under synthetic workloads. There are no standalone tests for the tables themselves.
