# Research: sources/gcc/zlib/old/visual-basic.txt

## Purpose
This document explains how to call zlib DLL entry points from older Visual Basic environments and records common interop pitfalls. It serves as binding guidance rather than library implementation, focusing on correct parameter passing and practical wrapper patterns.

## Important APIs/Data Structures
The central interfaces are Visual Basic `Declare Function` signatures for `compress`, `uncompress`, `gzopen`, `gzread`, `gzwrite`, `gzclose`, and `compress2`. It also documents a VB-side file format convention that appends the original uncompressed size as the last four bytes of a custom `.cpr` file so decompression can size its destination buffer correctly.

## Control Flow
The document begins with an FAQ about `compress()` returning `-5` (`Z_BUF_ERROR`), explaining that the compressed-buffer length must be passed by reference and initialized to the total output capacity. It then presents two interoperability patterns: direct Win16/Win32 declarations for basic DLL calls, and a fuller VB module that reads a file into byte arrays, calls `compress2` or `uncompress`, writes the compressed payload plus trailing original length, and reconstructs the original file during decompression.

## Dependencies
The guidance depends on `ZLIB.DLL` or `ZLIB32.DLL`, the calling conventions those DLLs expose, and VB runtime support for strings, byte arrays, `FileLen`, and binary file I/O. The examples also assume zlib’s buffer-sizing semantics, especially the need for the caller to manage destination lengths.

## Integration Points
This file is an integration document for non-C consumers. It maps zlib’s C ABI into VB4-era declarations and demonstrates how application code can wrap raw buffer APIs into file-oriented helpers. It complements DLL-export documentation by showing how higher-level languages must adapt to zlib’s by-reference length and binary-buffer model.

## Risks
The biggest risk is ABI mismatch: wrong by-value/by-reference declarations, string-versus-byte-array confusion, or using the wrong DLL name for Win16 vs Win32 leads to immediate corruption or `Z_BUF_ERROR`. The custom `.cpr` convention is also application-specific, not a zlib standard, so consumers could mistake it for gzip/zlib framing if the distinction is not documented.

## Test/Build Signals
There are no automated build rules here. Practical validation is that the declared functions return `SUCCESS`, compressed files can be decompressed back to byte-identical originals, and the reported `lngPercentSmaller` or manual buffer sizing behaves as expected without error `-5`.
