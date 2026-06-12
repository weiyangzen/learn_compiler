# Research: sources/linux/arch/x86/include/asm/svm.h

## Purpose
Provides a declaration-heavy architecture header for architecture-specific x86 declarations. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `__attribute__`, `hv_vmcb_enlightenments`, `vmcb_seg`, `vmcb_save_area`, `sev_es_save_area`, `ghcb_save_area`, `ghcb`, `vmcb`, ...
- Enums: `intercept_words`, `avic_ipi_failure_cause`
- Functions/helpers surfaced here: `__unused_size_checks`, `_is_valid`, `field`, `_if_valid`
- Notable macros/constants: `__SVM_H`, `TLB_CONTROL_DO_NOTHING`, `TLB_CONTROL_FLUSH_ALL_ASID`, `TLB_CONTROL_FLUSH_ASID`, `TLB_CONTROL_FLUSH_ASID_LOCAL`, `TLB_CONTROL_MASK`, `ERAP_CONTROL_ALLOW_LARGER_RAP`, `ERAP_CONTROL_CLEAR_RAP`, `V_TPR_MASK`, `V_IRQ_SHIFT`, `V_IRQ_MASK`, `V_GIF_SHIFT`, ...

## Control Flow
Inline helpers like `__unused_size_checks`, `_is_valid`, `field`, `_if_valid` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `__SVM_H`, `TLB_CONTROL_DO_NOTHING`, `TLB_CONTROL_FLUSH_ALL_ASID`, `TLB_CONTROL_FLUSH_ASID` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `uapi/asm/svm.h`, `uapi/asm/kvm.h`, `hyperv/hvhdk.h`
- Data/type definitions referenced directly: `__attribute__`, `hv_vmcb_enlightenments`, `vmcb_seg`, `vmcb_save_area`, `sev_es_save_area`, `ghcb_save_area`, `ghcb`, `vmcb`, ...
- Additional ABI markers: `intercept_words`, `avic_ipi_failure_cause`

## Integration Points
- Bridges kernel-internal code with a user-visible or virtualization ABI via included `uapi` definitions.
- Its type layouts are consumed across subsystem boundaries; notable structures include `__attribute__`, `hv_vmcb_enlightenments`, `vmcb_seg`, `vmcb_save_area`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- This header carries many compile-time knobs, so small macro edits can produce broad behavioral changes without a single obvious call site.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere svm.h is included.
- ABI signal: compat, virtualization, or userspace-facing build/tests should still match the declared layouts and constants.
