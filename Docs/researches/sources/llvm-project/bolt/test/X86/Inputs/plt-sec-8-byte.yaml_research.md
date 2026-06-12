# Research: sources/llvm-project/bolt/test/X86/Inputs/plt-sec-8-byte.yaml

## Purpose
This large YAML ELF fixture tests `.plt.sec` handling with eight-byte PLT entry characteristics. It gives BOLT a detailed executable object with dynamic relocations and multiple imported functions.

## Important APIs/Data Structures
The file is an x86-64 `!ELF` `ET_EXEC` document. Important sections include `.dynsym`, `.dynstr`, `.rela.dyn`, `.rela.plt`, `.plt`, `.plt.sec`, `.text`, and `.got`. Dynamic symbols include `printf`, `__libc_start_main`, `exit`, `__gmon_start__`, and transactional-memory clone-table hooks.

## Control Flow
The encoded program starts at an ELF entry point and reaches regular text plus PLT-sec call stubs. Calls to imported functions are mediated by `.plt`/`.plt.sec` and relocation entries. BOLT's effective control flow is section discovery, PLT classification, function parsing, and rewrite emission with relocated stubs intact.

## Dependencies
The fixture depends on LLVM YAML ELF support, dynamic relocation semantics, x86-64 PLT encodings, and BOLT's ability to handle nonstandard PLT entry sizing. It also models glibc startup and exit dependencies.

## Integration Points
The main integration points are BOLT's `.plt.sec` recognizer, relocation reader, dynamic symbol table handling, and executable-section classification. Its size and detailed symbol table provide coverage for interactions between PLT stubs, `.text`, `.got`, and dynamic imports.

## Risks
Assuming a fixed PLT entry size can misdecode this fixture. Rewriting `.plt.sec` as ordinary text, dropping associated relocation records, or mishandling imported `exit`/`printf` stubs would break the produced binary.

## Test/Build Signals
Signals include successful `yaml2obj` materialization, BOLT recognizing `.plt.sec` with the intended entry size, valid dynamic symbols after rewriting, and no diagnostics indicating confused function boundaries in PLT sections.
