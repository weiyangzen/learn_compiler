# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training.h

## Purpose
`link_dp_training.h` declares the common DP link-training API and helper surface used by specialized training implementations, PHY code, capability verification, and commit-time training flows.

## Important APIs/Data Structures
The header exposes top-level training (`perform_link_training_with_retries`, `dp_perform_link_training`), DPCD programming helpers, lane-status reads, LTTPR and channel-coding configuration, training setting decision helpers, lane-setting conversion/decision helpers, status predicates, training-pattern mapping, AUX interval utilities, and logging. It centers on `struct dc_link`, `struct link_resource`, `struct dc_link_settings`, `struct link_training_settings`, lane status/adjust unions, and `enum link_training_result`.

## Control Flow
The header has no executable logic but encodes the expected shared training sequence by grouping APIs for settings decision, DPCD configuration, lane-status polling, hardware pattern programming, link-loss checks, and retries. Specialized implementations can call the same low-level helpers to preserve consistent DPCD/HW behavior.

## Dependencies
It includes `link_service.h`, which supplies DP link settings, lane-count/rate enums, training-pattern enums, link-resource types, and lane status unions. The implementation depends on additional training and hardware headers.

## Integration Points
This header is included by generic training, 128b/132b training, PHY, capability verification, HPD link-loss parsing, and other DP protocol files. It is the contract between common training policy and encoding-specific training sequences.

## Risks
Many functions operate on mutable `link_training_settings`, so callers must preserve initialization and override ordering. The helper `dp_check_dpcd_reqeust_status` contains a misspelling in the exported name, which is ABI/API surface within the tree. Null or stale link/resource pointers cannot be guarded by the type system.

## Test/Build Signals
Build validation checks prototype consistency across all training files. Runtime signals include successful use of the same helper predicates and DPCD writes by both generic and specialized training flows.
