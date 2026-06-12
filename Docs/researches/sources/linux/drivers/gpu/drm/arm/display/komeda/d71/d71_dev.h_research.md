# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/d71/d71_dev.h

## Purpose
This header defines D71-specific private device and pipeline wrappers around generic Komeda structures and declares the D71 block-probing and dump entry points.

## Important APIs/data structures
`struct d71_pipeline` embeds `struct komeda_pipeline` and stores LPU, CU, DOU, and DOU forward-transform coefficient register bases. `struct d71_dev` stores global device state: discovered block counts, pipeline count, rich-layer count, line/vertical limits, dual-link/TBU flags, GCU/peripheral/scaler coefficient register bases, and per-pipeline pointers. APIs include `d71_probe_block()`, `d71_read_block_header()`, `d71_dump()`, and `d71_pipeline_funcs`.

## Control flow
Generic probe creates a `komeda_dev`; D71 enumeration allocates `d71_dev` and D71 pipelines, then fills these structures as register blocks are probed.

## Dependencies
It includes `komeda_dev.h`, `komeda_pipeline.h`, and `d71_regs.h`, so it depends on generic Komeda data structures and D71 register constants.

## Integration points
D71 device code stores `struct d71_dev` in `komeda_dev->chip_data`; component code converts generic pipelines back with `to_d71_pipeline()`.

## Risks
The embedded-struct relationship makes `container_of` correctness critical. Register-base fields must be populated before IRQ, dump, or update paths run.

## Test/build signals
Compile signals include successful type-checking of generic-to-D71 conversions. Runtime signals include successful block enumeration and usable debugfs register dumps.
