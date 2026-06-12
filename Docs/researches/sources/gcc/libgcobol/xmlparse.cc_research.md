# Research: sources/gcc/libgcobol/xmlparse.cc

## Purpose
`xmlparse.cc` implements the COBOL `XML PARSE` runtime support on top of libxml2 SAX parsing. It maps parser events and selected XML error concepts into COBOL callback invocations and runtime registers.

## Important APIs/data structures
- Error metadata:
  - `struct xml_ec_value_t { int ibm_code; const char msg[80]; }`
  - `xml_ec_values[]` maps many IBM-style XML exception codes to messages.
  - `xml_ec_value_of` and `xml_ec_value_str` perform lookup and range-based synthesis.
- COBOL callback/event state:
  - `static callback_t *cobol_callback`
  - `static cblc_field_t *xml_field_event`, `*xml_field_text`, `*xml_field_code`
  - `xml_event(...)` writes event names into the event field, points the text field at parser-owned text, clears code data, and invokes the COBOL callback.
- SAX layer:
  - many static handler functions such as `cdataBlock`, `characters`, `comment`, `processingInstruction`, `startElementNs`, `endElementNs`, `error`, `fatalError`, `warning`
  - `static xmlSAXHandler handlers`
  - `initialize_handlers(callback_t *callback)`
- Parsing context:
  - `context_t` owns `xmlParserCtxt *ctxt`, initializes logging, creates a push parser, feeds chunks with `push`, and frees context in `done`.
- Exported entry points:
  - `extern "C" int __gg__xml_parse_done()`
  - `extern "C" int __gg__xml_parse(...)`
- Internal helper:
  - `xml_push_parse(...)` appears to be a partially wired push-parser path.

## Control flow
`__gg__xml_parse` stores the COBOL event/code/text fields, initializes SAX handlers with the supplied callback, and runs `xmlSAXUserParseMemory` over the provided input slice. As libxml2 encounters XML structures, handler functions translate them into COBOL event names like `START-OF-ELEMENT`, `END-OF-ELEMENT`, `CONTENT-CHARACTERS`, or `PROCESSING-INSTRUCTION-TARGET`, then call back into COBOL through `cobol_callback`. On top-level parse failure, the function queries libxml2 for the last error and prints a diagnostic. Separately, `context_t` and `xml_push_parse` show an alternate incremental parsing path using `xmlCreatePushParserCtxt` and `xmlParseChunk`; `__gg__xml_parse_done` frees that context.

## Dependencies
- External library: libxml2 headers `libxml/SAX2.h` and `libxml/parser.h`.
- Internal runtime headers: `config.h`, `libgcobol-fp.h`, `ec.h`, `common-defs.h`, `io.h`, `gcobolio.h`, `libgcobol.h`.
- Uses `syslog`, `openlog`, and standard libc utilities.

## Integration points
- Connects the XML parser directly to COBOL runtime field descriptors (`cblc_field_t`) and callback machinery.
- Depends on event names and XML-CODE/XML-TEXT conventions matching the COBOL-side `XML PARSE` implementation.
- The push-parser scaffolding suggests integration with chunked parsing entry points elsewhere in the runtime, even though the current direct path uses `xmlSAXUserParseMemory`.

## Risks
- `xml_field_text->data` is set to parser-owned buffers or cast-away-const libxml memory; lifetime and mutability assumptions are delicate.
- `xml_field_code->data = 0` clears only the pointer, not a numeric code field value, so exception-code handling looks incomplete.
- The code contains unfinished or disabled areas: `xml_push_parse` ends with `assert(nullptr == "function not ready and not called")`, and many SAX callbacks are present but unused or diagnostic-only.
- Global static callback/event state makes the parser non-reentrant and not thread-safe.
- Error handling mixes syslog, stderr, and partial IBM code tables, which suggests integration is still evolving.

## Test/build signals
- Build requires libxml2 headers and linkage.
- Useful tests should cover element events, character data, comments, processing instructions, malformed XML, encoding mismatches, and incremental parsing if the push path is enabled.
- The presence of debug output gates via the `XMLPARSE` environment variable is a helpful tracing signal during manual validation.
