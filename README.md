# WEXTL for Claude

WEXTL runs workflows: a trigger, then steps (nodes) that work with your apps. This plugin connects Claude to the WEXTL MCP server at https://wextl.com/api/mcp. Ask Claude to build a workflow from your goal, connect your apps through a sign-in link, test it with real runs, schedule it and Go Live after you say yes. When a run fails, it finds the cause and fixes it with you.

Test runs show in your run history and use run credits. You don't need a plan to connect, build or test. Turning a workflow on needs a paid plan that includes MCP access.

## Install

In Claude Code:

```bash
/plugin marketplace add wextlcom/wextl-claude-plugin
/plugin install wextl@wextl
```

Then:

1. Start Claude Code and type /mcp.
2. Pick wextl and choose Authenticate. Your browser opens WEXTL.
3. If the browser does not open, copy the address Claude Code prints and open it yourself.

Without the plugin, add only the server in Claude Code:

```bash
claude mcp add --transport http wextl https://wextl.com/api/mcp
```

You sign in to WEXTL in your browser and pick the organization. You never paste a key.

## What is inside

- The WEXTL address. No keys, no tokens.
- Skills:
  - `wextl`: what WEXTL is and the rules your AI follows with it.
  - `build-workflow`: Build, test and put live a WEXTL workflow from a goal, and prove it works.
  - `connect-app`: Connect an app to WEXTL through a sign-in link, without any secret in the chat.
  - `fix-failed-run`: Find why a run failed, fix the workflow with the person, and prove the fix.
  - `review-pending-changes`: Show what changed in the draft of a workflow and put it live, or drop it, as the person decides.

Every file here is generated from WEXTL. A change made here is overwritten by the next release.

## Links

- Setup guide: https://wextl.com/docs/mcp
- Privacy policy: https://wextl.com/policy
- Terms: https://wextl.com/terms
- Support: support@wextl.com

## License

MIT, see LICENSE.
