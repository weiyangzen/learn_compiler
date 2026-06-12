# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/link_enc_cfg.h

## Purpose
`link_enc_cfg.h` declares the dynamic DIG link encoder assignment API. It tracks which display endpoints use scarce link encoder resources, with special handling for mappable and unmappable endpoints.

## Important APIs/Data Structures
The API includes initialization and state copy, assignment and unassignment, mappable-transmitter checks, lookup of streams/links/encoders by engine or link, next-available encoder selection, current-state stream lookup, availability checks, assignment validation, and transient-mode setup. It operates on `dc`, `dc_state`, `dc_stream_state`, `dc_link`, `link_encoder`, and resource context assignment tables defined elsewhere.

## Control Flow
The main assignment flow initializes resource tracking, then `link_enc_cfg_link_encs_assign` loops over streams twice: first assigning encoders to unmappable endpoints, then to mappable endpoints. During commits, transient mode allows current and new assignments to be accessible while hardware transitions.

## Dependencies
It includes `core_types.h`, which exposes DC private state, links, streams, and resource contexts.

## Integration Points
Resource mapping, link service, and encoder enable sequences consult this API to determine which DIG encoder should drive each endpoint. The assignment records correspond to `link_enc_assignment` entries in resource context.

## Risks
Assignment validity is central to multi-display correctness; stale assignments can route streams to wrong encoders. Transient mode must only be entered with valid new assignments. USB4/DPIA and mappable endpoints make engine-to-endpoint identity nontrivial.

## Test/Build Signals
Build signals are callers matching prototypes. Runtime signals include successful hotplug/modeset across multiple displays, correct encoder reuse after stream removal, and validation failures when assignment constraints are violated.
