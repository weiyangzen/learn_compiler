# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerSHA1.cpp

## Purpose

`FuzzerSHA1.cpp` provides libFuzzer's private SHA1 implementation and convenience hashing functions used for corpus filenames, artifact names, and base-input diagnostics.

## Important APIs and Data Structures

- Internal `sha1nfo` state tracks digest words, byte buffer, byte count, and buffer offset.
- Internal routines include `sha1_init()`, `sha1_hashBlock()`, `sha1_addUncounted()`, `sha1_writebyte()`, `sha1_write()`, and `sha1_pad()`.
- Public functions are `ComputeSHA1()`, `Sha1ToString()`, and `Hash(const Unit &U)`.

## Control Flow

`ComputeSHA1()` initializes the state, writes the byte stream, pads/finalizes it, and copies the 20-byte digest to the caller. `Sha1ToString()` formats digest bytes as lowercase hex. `Hash()` computes and stringifies a unit digest in one step.

## Dependencies

The implementation includes `FuzzerDefs.h` and `FuzzerSHA1.h`, and uses standard integer and string operations. The SHA1 core is private to libFuzzer rather than depending on an external crypto library.

## Integration Points

`FuzzerLoop.cpp` uses hashes for output corpus paths, crash/timeout/OOM artifact names, current base-unit reporting, feature file names, and mutation graph vertices.

## Risks

This is identity hashing, not a security boundary. Endianness and padding correctness are important because corpus filenames must remain stable across platforms. Any change to digest formatting changes on-disk corpus naming.

## Test and Build Signals

Signals include stable 40-character hex hashes for known inputs, identical corpus file names across repeated runs, and no collisions in ordinary corpus workflows beyond SHA1's theoretical properties.
