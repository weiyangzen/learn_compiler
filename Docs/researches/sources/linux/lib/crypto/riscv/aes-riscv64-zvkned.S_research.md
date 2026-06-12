# Research: sources/linux/lib/crypto/riscv/aes-riscv64-zvkned.S

## Purpose

`aes-riscv64-zvkned.S` implements single-block AES encrypt and decrypt using the RISC-V vector AES extension `Zvkned`. It is the assembly backend for the RISC-V AES architecture hook.

## Important APIs and Data Structures

- Exported symbols: `aes_encrypt_zvkned` and `aes_decrypt_zvkned`.
- Arguments are round keys in `a0`, key length in `a1`, output in `a2`, and input in `a3`.
- The file includes `../../arch/riscv/crypto/aes-macros.S`, which supplies `aes_begin` and `aes_crypt`.
- Vector register `v16` holds the 128-bit AES block as four 32-bit lanes.

## Control Flow

Each public function enters the `aes_crypt_zvkned` macro. `aes_begin` dispatches based on key length to the 128-, 192-, or 256-bit sequence. The selected path loads one block with `vle32.v`, runs the AES encrypt or decrypt macro with the standard round keys, stores the result with `vse32.v`, and returns.

## Dependencies

The file requires RV64I, RISC-V vector support with VLEN at least 128, the `Zvkned` extension, Linux linkage macros, and the shared RISC-V AES macro include.

## Integration Points

`sources/linux/lib/crypto/riscv/aes.h` declares these functions and calls them between `kernel_vector_begin()` and `kernel_vector_end()` when the `have_zvkned` static key is enabled.

## Risks

The decrypt path uses standard encryption round keys, unlike the generic fallback that uses inverse round keys; wrapper key preparation must keep both available. The assembly assumes vector state is already enabled and that VLEN is sufficient. Key length dispatch must match AES key-size constants used by C code.

## Test and Build Signals

Build signals include assembler support for `.option arch, +zvkned` and successful inclusion of AES macros. Runtime signals include AES 128/192/256 encrypt/decrypt known-answer tests and generic-vs-vector comparisons on hardware or emulation exposing `Zvkned`.
