# Research: sources/linux/drivers/gpu/drm/amd/include/vangogh_ip_offset.h

## Purpose

`vangogh_ip_offset.h` is a hardware register base-offset catalog for AMD's VanGogh GPU/display platform. It provides compile-time constants for the base address segments of VanGogh IP blocks such as ACP, ATHUB, CLK, DF, DCN, DPCS, FCH, FUSE, GC, HDP, ISP, MMHUB, MP0, MP1, MP2, NBIO, OSSSYS, PCIE0, SMUIO, THM, UMC, USB, and VCN.

The file is data-only. It lets other AMDGPU and display code address registers by combining register-specific offsets with the correct IP base segment and instance. The repeated zero entries reserve a uniform table shape for absent instances or unused segments while preserving a common indexing contract across all listed IPs.

## Important APIs and Data Structures

- `MAX_INSTANCE` is `8`, defining the number of instance slots in every IP base table.
- `MAX_SEGMENT` is `6`, defining the number of segment slots per instance.
- `struct IP_BASE_INSTANCE` contains `unsigned int segment[MAX_SEGMENT]`, the segment base values for one IP instance.
- `struct IP_BASE` contains `struct IP_BASE_INSTANCE instance[MAX_INSTANCE]` and is marked `__maybe_unused`, allowing static const tables to be included by translation units that only need macro constants.
- Static constant `struct IP_BASE` tables include one table per IP block: `ACP_BASE`, `ATHUB_BASE`, `CLK_BASE`, `DF_BASE`, `DCN_BASE`, `DPCS_BASE`, `FCH_BASE`, `FUSE_BASE`, `GC_BASE`, `HDP_BASE`, `ISP_BASE`, `MMHUB_BASE`, `MP0_BASE`, `MP1_BASE`, `MP2_BASE`, `NBIO_BASE`, `OSSSYS_BASE`, `PCIE0_BASE`, `SMUIO_BASE`, `THM_BASE`, `UMC_BASE`, `USB_BASE`, and `VCN_BASE`.
- Macro mirrors named `<IP>_BASE__INST<n>_SEG<m>` expose the same constants as preprocessor values. These cover all eight instances and six segments for each IP block.

Notable populated patterns:

- Most IP blocks only populate instance 0 and leave instances 1 through 7 as zeros.
- `CLK_BASE` populates all eight instances with two nonzero segments each.
- `UMC_BASE` populates instances 0 through 3.
- `USB_BASE` populates instances 0 through 2.
- `SMUIO_BASE` populates instances 0 and 1.
- `DCN_BASE` and `DPCS_BASE` share the same populated instance 0 segment values.
- `MP0_BASE` and `MP1_BASE` share the same populated instance 0 segment values.
- `NBIO_BASE` and `PCIE0_BASE` share the same populated instance 0 segment values.

## Control Flow

There is no runtime control flow in this header. Inclusion creates static constant objects and macro definitions. Control flow lives in consumers that select an IP block, instance, and segment, then use the resulting base offset for register access.

The implicit lookup flow is:

1. A consumer includes the header for VanGogh-specific register bases.
2. The consumer chooses a hardware IP block table or macro.
3. The consumer selects an instance index in the range `0..7`.
4. The consumer selects a segment index in the range `0..5`.
5. A register-specific offset is added to the selected base value by the caller-side register access logic.

Zero values are meaningful as placeholders. They may mean an unused segment, an absent instance, or a valid base of zero depending on the specific IP block and consumer convention, so callers must not blindly treat every zero as invalid without hardware context.

## Dependencies

This header depends on kernel-style compilation context for `__maybe_unused`. It does not include the header that defines that attribute itself, so it is expected to be included from AMDGPU/display source files that already have the normal Linux kernel attribute definitions in scope.

There are no function calls, no external symbols, and no dynamic allocation. The only direct language dependencies are C preprocessor macros, fixed-size arrays, static const initializers, and unsigned integer literals.

## Integration Points

The main integration point is AMDGPU register addressing. Consumers can use the static `IP_BASE` tables as array-shaped data, typically assigning or reading entries as `instance[i].segment[j]`, or use the generated macro names in register definition code. Table users get a uniform runtime-indexable layout, while macro users get compile-time constants suitable for generated register headers and direct offset expressions.

The table shape matches the broader AMDGPU device model that stores per-hardware-IP register offset arrays. Code that initializes or reads per-IP offsets can cast or copy these `IP_BASE_INSTANCE` entries into driver register offset storage, while display and SMU code can include the header to resolve VanGogh-specific DCN, clock, SMUIO, and related base constants.

Because this file uses generic names such as `MAX_INSTANCE`, `MAX_SEGMENT`, `IP_BASE_INSTANCE`, and `IP_BASE`, it is best included in narrow source files rather than exposed through broad public headers. Multiple IP-offset headers with the same type and macro names in one translation unit could collide unless include order and guards prevent it.

## Risks

- The data appears generated and hardware-specific. A wrong literal silently redirects register access to the wrong MMIO/SMN region, which can cause display, power, multimedia, memory-controller, or GPU initialization failures.
- The duplicated table and macro representations must stay synchronized. If one side is edited without the other, table-based and macro-based consumers can disagree.
- The generic `MAX_INSTANCE`, `MAX_SEGMENT`, `struct IP_BASE_INSTANCE`, and `struct IP_BASE` names can conflict with similar AMD IP offset headers if included together.
- Bounds are not enforced by this header. Any consumer indexing beyond eight instances or six segments would be a caller bug.
- Zero placeholders require care. Some blocks intentionally use `0x00000000` as a populated segment value, while many other zero entries represent unused slots.
- The `__maybe_unused` dependency is implicit. Including this header outside normal kernel/driver context may fail unless that macro is defined.

## Test/Build Signals

Useful build signals are compiler success for translation units that include this header and no redefinition warnings/errors for the generic macros and structs. Because the file is static data, there are no unit-testable functions inside it.

Runtime validation would come indirectly from VanGogh AMDGPU/display initialization: successful register reads/writes through affected IP blocks, working DCN display bring-up, clock/SMU communication, VCN multimedia initialization, USB/UMC-related register access where applicable, and absence of MMIO fault or timeout logs tied to base-address calculations.

Static review should verify that every `struct IP_BASE` initializer has exactly eight instances and each instance has exactly six segment entries, and that every `<IP>_BASE__INST<n>_SEG<m>` macro matches the corresponding table value.
