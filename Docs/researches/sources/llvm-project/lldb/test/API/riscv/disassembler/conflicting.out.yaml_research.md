# Research: sources/llvm-project/lldb/test/API/riscv/disassembler/conflicting.out.yaml

## Purpose
- Describes a synthetic ELF object fixture consumed by `yaml2obj` for adjacent LLDB tests in `sources/llvm-project/lldb/test/API/riscv/disassembler`.
- The file header targets EM_RISCV with ELFCLASS64.

## Important APIs/Data Structures
- ELF sections include `.text`, `.riscv.attributes`, `main`, `function_with_zcd_instructions`, `function_with_zcmp_extension`.
- Section/file types present include `ET_DYN`, `SHT_PROGBITS`, `SHT_RISCV_ATTRIBUTES`, `STT_FUNC`.
- Symbol records include `.text` as `SHT_PROGBITS`, `.riscv.attributes` as `SHT_RISCV_ATTRIBUTES`, `main` as `STT_FUNC`, `function_with_zcd_instructions` as `STT_FUNC`, `function_with_zcmp_extension` as `STT_FUNC`.
- Embedded byte payloads include `EF002002AA87172500000335A5A782653000137101FF814601470A88EFF05FFD029097210000938161298280010017250000130525A9972700009387A7A86388A7009727000083B7E7A491C38287828017250000130505A797250000938585A6898D93D73540FD91BE95858599C59727000083B7A7A291C3828782809727000083C747A49DE7411106E49727000083B7E79F91C717250000033545A28297EFF01FF9A260854717270000230DF7A041018280828071BF011106EC22E8001001452330A4FE2326A4FEEF004001EF008002033504FEE260426405618280411106E422E0000802A006A42AA82EACA260026441018280411106E422E0000872B866AC26AC72BEA260026441018280`, `4174000000726973637600016A00000004100572763634693270315F6D3270305F613270315F663270325F643270325F633270305F7A696373723270305F7A6966656E6365693270305F7A6D6D756C3170305F7A61616D6F3170305F7A616C7273633170305F7A63613170305F7A636D7031703000`.

## Control Flow
- There is no executable source control flow in this YAML; control is declarative. The test converts it to an object file, loads it into LLDB, and observes section/symbol behavior.
- The fixture varies `.text` and `.comment` sizes/types so unified-section-list merge logic can prefer or preserve the correct section data.

## Dependencies
- Depends on LLVM `yaml2obj` schema for ELF, including valid `FileHeader`, `ProgramHeaders`, `Sections`, and `Symbols` keys.

## Integration Points
- Integrated by Python tests that call `self.yaml2obj(...)` and then `target symbols add` or `CreateTarget` against the generated artifact.

## Risks
- Small edits to section names, types, addresses, sizes, or content bytes can invalidate exact byte comparisons in the Python test.

## Test and Build Signals
- Build signal is successful `yaml2obj` conversion. Test signal is LLDB reporting the expected section validity, size, type, and raw bytes.
