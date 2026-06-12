# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-rds-gen.h

## Purpose
`vivid-rds-gen.h` defines the vivid RDS generator buffer size/timing constants, generator state structure, and generation/fill prototypes.

## Important APIs/Data Structures
Constants define 57 groups, four blocks per group, total block count, and `VIVID_RDS_NSEC_PER_BLK` for a five-second cycle. `struct vivid_rds_gen` stores generated `struct v4l2_rds_data` blocks and RDS/RBDS metadata fields. APIs are `vivid_rds_gen_fill()` and `vivid_rds_generate()`.

## Control Flow
Radio code fills the structure from default or TX control values, calls generate, then RX/TX block I/O indexes into the generated cyclic block array by elapsed time.

## Dependencies
It requires V4L2 RDS data types and `NSEC_PER_SEC` visibility from includers.

## Integration Points
Used by radio common, RX, and TX files. Timing constants drive read/write blocking cadence.

## Risks
Changing group/block constants changes RDS cadence and buffer ABI expectations inside vivid. The structure embeds fixed string sizes for PS name and radiotext.

## Test/Build Signals
Build checks type and constant visibility. Runtime validation is RDS block timing and cyclic wrap over the generated buffer.
