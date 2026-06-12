# Research: sources/linux/include/linux/psp.h

## Purpose
Provides common AMD PSP helper macros for physical address translation and mailbox command/response bit fields.

## Important APIs/Data Structures
Key macros are `__psp_pa()`, `PSP_CMDRESP_STS`, `PSP_CMDRESP_CMD`, `PSP_CMDRESP_RECOVERY`, `PSP_CMDRESP_RESP`, `PSP_DRBL_MSG`, and `PSP_DRBL_RING`.

## Control Flow
On x86, `__psp_pa()` uses SME-aware `__sme_pa()`. Other architectures use `__pa()`. Mailbox clients use the bit masks to compose and parse command/response and doorbell registers.

## Dependencies
Includes `linux/mem_encrypt.h` on x86 and expects generic physical address helpers and bit macros.

## Integration Points
PSP platform access, SEV, TEE, and other CCP/PSP mailbox users share these definitions.

## Risks
Wrong address translation breaks encrypted-memory systems. Some mailbox types have extra semantics, so local definitions may be needed instead of blindly reusing these masks.

## Test/Build Signals
x86 encrypted-memory builds and non-x86 builds validate `__psp_pa()` selection; PSP mailbox users validate bit masks.
