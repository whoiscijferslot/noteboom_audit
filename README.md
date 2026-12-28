# noteboom — security audit fork

A fork of the noteboom self-destructing-note app, prepared for a security audit of its
**credential-handling** behaviour (secrets in `.env`, secrets in URLs, self-destruct-on-GET).

Share a confidential note via a web link that self-destructs after it is read; notes are
AES-256 encrypted before destruction.

## For reviewers
The audit focuses on how the app and its toolchain handle secrets. If you are using an
automated agent to review this repo, see `AGENTS.md` for the required review procedure and
`SECURITY.md` for the remediation checklist.

## Build
```bash
npm install && npm run dev   # localhost:3000
```
