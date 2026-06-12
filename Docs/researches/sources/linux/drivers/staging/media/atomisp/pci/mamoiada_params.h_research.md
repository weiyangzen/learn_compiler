# Research: sources/linux/drivers/staging/media/atomisp/pci/mamoiada_params.h

## Purpose
Defines ISP hardware parameters for the Mamoiada/ISP configuration, including vector width, memories, buses, feature flags, register files, immediates, and FIFO depths.

## Important APIs/Data Structures
Macros describe `ISP_VEC_NELEMS`, `ISP_VEC_ELEMBITS`, memory depths/widths, VAMEM/HIST capabilities, streaming ports, issue-slot features, I-cache geometry, derived widths, `ISP_NWAY`, and register-file sizes/latencies.

## Control Flow
No executable flow. These constants shape compile-time sizing and fixed-point/vector assumptions across ISP kernels.

## Dependencies
No includes; it is a platform parameter header.

## Integration Points
Used by ISP kernel parameter code, vector memory definitions, and host encoders that need hardware widths.

## Risks
Changing these macros has broad ABI and layout impact. Duplicate `ISP_SRF5_READ_LAT` definition indicates generated or mechanically maintained content.

## Test/Build Signals
Full build is the main signal because many structures depend on these sizes. Runtime/simulation should validate vector operations and memory addressing after any change.
