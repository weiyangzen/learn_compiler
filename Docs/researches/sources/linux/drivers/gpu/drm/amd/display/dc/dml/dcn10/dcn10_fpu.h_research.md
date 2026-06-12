# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn10/dcn10_fpu.h

## Purpose

This header exposes the DCN1.0 FPU-protected resource-construction hook implemented in `dcn10_fpu.c`. It is the public include boundary for code that needs to invoke DCN1.0 floating-point-sensitive setup without including the implementation file.

## Important APIs/Data Structures

- `dcn10_resource_construct_fp(struct dc *dc)`: declaration for the DCN1.0 constructor adjustment function. The implementation asserts that floating-point access is already enabled and mutates DML/DCN SOC/IP resource parameters based on ASIC version, revision, and memory-channel count.

The header declares no data structures. It relies on `struct dc` being visible to consumers through surrounding include order or prior declarations in the including source.

## Control Flow

There is no runtime control flow in the header. It contains an include guard and a single function prototype.

## Dependencies

The file has no explicit includes. Consumers must include appropriate Display Core type definitions before using the prototype if `struct dc` is not already declared in their compilation unit.

The implementation dependency is `dcn10_fpu.c`, where the function requires caller-managed DC FPU protection.

## Integration Points

This header is used by DCN1 resource construction code to call into the FPU-isolated implementation. It separates the non-FPU resource-construction path from the FPU-capable code file while keeping the call surface narrow.

Because the function is FPU-sensitive, callers should enter through existing DC FP protection conventions before invoking it. The header itself does not enforce that policy; enforcement happens in the implementation via `dc_assert_fp_enabled()`.

## Risks

The small API surface is intentional. Adding more declarations here would expand the FPU call surface and require each implementation to follow the documented convention in `dcn10_fpu.c`.

The missing explicit forward declaration or include for `struct dc` can make the header dependent on include order. That matches local style, but moving it into a different include context could expose type-declaration warnings or errors.

## Test/Build Signals

The main build signal is that consumers including this header compile without implicit type or prototype errors. Runtime validation belongs to the implementation: no FP assertion warnings when the constructor hook is called, and correct DCN1 resource/bounding-box initialization after the call.
